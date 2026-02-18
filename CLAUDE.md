# Crawl4AI VPS Setup

Jesteś Claude Code. Twoje zadanie: postawić Crawl4AI (self-hosted web scraper z MCP) na VPS gdzie Traefik (reverse proxy) już działa.

## Architektura

```
Browser/Claude Code → Traefik (już działa) → Crawl4AI (stawiamy)
```

- **Traefik** — reverse proxy z auto-SSL (Let's Encrypt). Postawiony przez Hostinger Docker Manager. Nasłuchuje na portach 80/443, robi HTTP→HTTPS redirect.
- **Crawl4AI** — self-hosted scraper z API REST + MCP (SSE transport). Chromium w Dockerze.
- **Sieć** — `traefik-proxy` (external Docker network, już istnieje). Crawl4AI dołącza do niej.

### Dual-auth (kluczowe!)

Crawl4AI ma dwa interfejsy:
- **Dashboard/Playground** (przeglądarka) → chroniony BasicAuth w Traefik (ludzie wpisują login/hasło)
- **API + MCP** (endpointy `/crawl`, `/mcp`, `/health`, `/md`) → chroniony Bearer tokenem w samej aplikacji (maszyny wysyłają header)

Problem: Traefik BasicAuth i Bearer token oba używają headera `Authorization`. Jeśli dasz BasicAuth na cały serwis, Traefik przechwytuje Bearer i API nie działa.

Rozwiązanie: **Dual-router pattern** — dwa osobne routery Traefik na tym samym serwisie, z różnym path matching i różnym middleware. Szczegóły w Fazie 3.

## Styl pracy

- **Język:** Polski
- **Announce before acting:** Zawsze powiedz CO robisz ZANIM wykonasz komendę
- **Status cards:** Po każdej fazie pokaż podsumowanie. Ramki ASCII (╔║╚) OK dla krótkich wartości. Gdy wartości są długie (URL-e, tokeny, hashe) — użyj poziomych linii (════) bez bocznych krawędzi, bo się rozjeżdżają w terminalu.
- **Fazy:** Realizuj fazy po kolei. Nie przeskakuj.
- **Błędy:** Jeśli coś nie zadziała — diagnozuj, napraw, pokaż co poszło nie tak. Nie idź dalej z broken state.

## Inputs

Na samym starcie zapytaj o WSZYSTKO naraz (jedno pytanie, nie pięć osobnych):

| Input | Opis | Default |
|-------|------|---------|
| IP VPS | Adres IP serwera | — |
| Subdomena | Domena dla Crawl4AI (np. `crawl4ai.example.com`) | — |
| Username BasicAuth | Login do dashboardu Crawl4AI | `admin` |
| Hasło root do VPS | Potrzebne TYLKO jeśli nie masz klucza SSH. Po Fazie 0 już niepotrzebne. | — |

Po zebraniu inputów — nie pytaj o nic więcej. Generuj credentials automatycznie.

---

## Faza 0: SSH Key Setup

Sprawdź czy klucz SSH już istnieje:
```bash
ls -la ~/.ssh/id_ed25519.pub 2>/dev/null && echo "KEY EXISTS" || echo "NO KEY"
```

### Jeśli klucz ISTNIEJE → pomiń resztę Fazy 0, idź do Fazy 1.

### Jeśli klucza BRAK:

#### 0.1 Generuj parę kluczy
```bash
ssh-keygen -t ed25519 -C "claude-code-vps" -f ~/.ssh/id_ed25519 -N ""
```
- `-t ed25519` — najszybszy i najbezpieczniejszy algorytm
- `-N ""` — bez passphrase (Claude Code nie umie wpisać passphrase przy każdym SSH)
- Klucz prywatny: `~/.ssh/id_ed25519` (zostaje na Twoim komputerze, NIGDY go nie wysyłaj)
- Klucz publiczny: `~/.ssh/id_ed25519.pub` (ten kopiujemy na VPS)

#### 0.2 Skopiuj klucz publiczny na VPS
```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@IP
```
Poprosi o hasło root — to OSTATNI raz kiedy używasz hasła. Od teraz SSH loguje kluczem.

#### 0.3 Test połączenia kluczem
```bash
ssh -i ~/.ssh/id_ed25519 -o ConnectTimeout=10 root@IP "echo 'SSH KEY OK'"
```
Jeśli pyta o hasło → klucz nie został dodany. Sprawdź: `ssh -vvv` dla debugowania.

#### 0.4 Status card
```
╔══════════════════════════════════════╗
║        SSH KEY SETUP                ║
╠══════════════════════════════════════╣
║ Key generated:   ~/.ssh/id_ed25519  ║
║ Key copied:      root@IP            ║
║ Passwordless:    ✅ / ❌            ║
╚══════════════════════════════════════╝
```

**Powiedz użytkownikowi wprost:**
- "Klucz SSH został wygenerowany i skopiowany na serwer."
- "Od teraz logujesz się kluczem, nie hasłem. Hasło do SSH nie jest już potrzebne."
- "Twój klucz prywatny to `~/.ssh/id_ed25519` — nie udostępniaj go nikomu."
- "Gdybyś chciał połączyć się z VPS ręcznie, komenda to: `ssh -i ~/.ssh/id_ed25519 root@IP`"

Od tego momentu WSZYSTKIE komendy SSH używają klucza: `ssh -i ~/.ssh/id_ed25519 root@IP`

---

## Faza 1: Połącz i oceń VPS

### 1.1 Test SSH
```bash
ssh -i ~/.ssh/id_ed25519 -o ConnectTimeout=10 root@IP "echo 'SSH OK'"
```
Jeśli nie działa → powiedz co jest nie tak i STOP.

### 1.2 Assessment (jedna sesja SSH)
Sprawdź WSZYSTKO jedną komendą:
```bash
ssh -i KLUCZ root@IP "
echo '=== Docker ===' && docker --version && docker compose version &&
echo '=== Traefik ===' && docker ps --filter name=traefik --format '{{.Names}} {{.Status}}' &&
echo '=== Network ===' && docker network ls --filter name=traefik-proxy --format '{{.Name}}' &&
echo '=== Existing Crawl4AI ===' && docker ps -a --filter name=crawl4ai --format '{{.Names}} {{.Status}}' &&
echo '=== Ports ===' && ss -tlnp | grep -E ':80|:443' &&
echo '=== Resources ===' && free -h | head -2 && df -h / | tail -1 &&
echo '=== Cert Resolver ===' && docker inspect \$(docker ps --filter name=traefik -q) --format '{{json .Args}}' 2>/dev/null | tr ',' '\n' | grep -i certresolver
"
```

### 1.3 Istniejący Crawl4AI?

Jeśli assessment wykrył kontener `crawl4ai` (running lub stopped) → **STOP i zapytaj użytkownika:**

"Na serwerze jest już kontener Crawl4AI. Co robimy?"
- **Usuń i postaw od nowa** — usunę stary kontener i postawię nowy z prawidłową konfiguracją
- **Przerwij** — nie ruszam tego co jest

Jeśli użytkownik wybierze usunięcie:
```bash
ssh -i KLUCZ root@IP "docker stop crawl4ai 2>/dev/null; docker rm crawl4ai 2>/dev/null; echo 'Old container removed'"
```
Sprawdź też czy jest stary katalog `/root/crawl4ai/` — jeśli tak, zapytaj czy usunąć.

### 1.4 Status card
Pokaż wyniki assessment:
```
╔══════════════════════════════════════╗
║        VPS ASSESSMENT               ║
╠══════════════════════════════════════╣
║ SSH:              ✅ / ❌            ║
║ Docker:           version / ❌      ║
║ Docker Compose:   version / ❌      ║
║ Traefik:          running / ❌      ║
║ Network:          traefik-proxy / ❌ ║
║ Existing C4AI:    brak / ZNALEZIONY ║
║ Porty 80/443:     zajęte (Traefik)  ║
║ RAM:              X GB free         ║
║ Disk:             X GB free         ║
║ Cert resolver:    nazwa             ║
╚══════════════════════════════════════╝
```

**Wymagania minimalne:**
- Docker + Compose działają
- Traefik running
- Sieć `traefik-proxy` istnieje
- Brak istniejącego kontenera crawl4ai (lub użytkownik potwierdził usunięcie)
- Min. 1 GB RAM free, 5 GB disk free

Jeśli Traefik NIE działa → STOP. Powiedz: "Traefik musi działać zanim postawimy Crawl4AI. Wróć do Hostinger Docker Manager i uruchom Traefik."

**WAŻNE:** Zapamiętaj nazwę cert resolvera z Traefik config (prawdopodobnie `letsencrypt`). Użyjesz jej w Fazie 3.

---

## Faza 2: Generowanie credentials

Wszystko generujesz na VPS (tam jest openssl).

### 2.1 API Token
```bash
ssh -i KLUCZ root@IP "openssl rand -hex 32"
```
Zapisz wynik — to będzie `CRAWL4AI_API_TOKEN`.

### 2.2 BasicAuth password + hash

**KRYTYCZNE:** Generuj hasło BEZ znaków specjalnych (!, $, #, &, `, \). Znaki specjalne powodują problemy z bash history expansion przez SSH.

```bash
ssh -i KLUCZ root@IP "
# Generuj bezpieczne hasło (alfanumeryczne, 20 znaków)
PASS=\$(openssl rand -base64 15 | tr -dc 'a-zA-Z0-9' | head -c 20)
echo \"Password: \$PASS\"
# Hash przez stdin (NIGDY jako argument CLI!)
HASH=\$(printf '%s' \"\$PASS\" | openssl passwd -apr1 -stdin)
echo \"Hash: \$HASH\"
"
```

**Dlaczego `printf` + stdin?**
Bash history expansion zamienia `!` na poprzednią komendę nawet w single quotes przy przekazywaniu przez SSH. `htpasswd -nb user 'haslo!'` generuje hash dla `haslo\!` zamiast `haslo!`. Hasło działa z curl na VPS, ale nie z przeglądarki. Stdin omija ten problem całkowicie.

### 2.3 Zapisz credentials do .env na VPS

```bash
ssh -i KLUCZ root@IP "mkdir -p /root/crawl4ai && cat > /root/crawl4ai/.env << 'ENVEOF'
CRAWL4AI_API_TOKEN=WSTAW_TOKEN
CRAWL4AI_DOMAIN=WSTAW_DOMENE
BASIC_AUTH_USER=WSTAW_USERA
BASIC_AUTH_PASS=WSTAW_HASLO_PLAINTEXT
BASIC_AUTH_HASH=WSTAW_HASH
ENVEOF
"
```

### 2.4 Status card
```
╔══════════════════════════════════════╗
║        CREDENTIALS                  ║
╠══════════════════════════════════════╣
║ API Token:    fd9d4d...  (64 chars) ║
║ BasicAuth:    admin / XxYyZz...     ║
║ Hash:         $apr1$...             ║
║ .env saved:   /root/crawl4ai/.env   ║
╚══════════════════════════════════════╝
```

---

## Faza 3: Docker Compose + Deploy

### 3.1 Generuj docker-compose.yml

Stwórz plik `/root/crawl4ai/docker-compose.yml` z poniższą strukturą.

**WAŻNE przy generowaniu:**
- `CERT_RESOLVER` = nazwa cert resolvera z Fazy 1 (np. `letsencrypt`)
- `DOMAIN` = subdomena z inputów
- `BASIC_AUTH_HASH` = hash z Fazy 2, z każdym `$` zamieniony na `$$` (escape dla docker-compose)
- `BASIC_AUTH_USER` = username z inputów

```yaml
services:
  crawl4ai:
    image: unclecode/crawl4ai:latest
    container_name: crawl4ai
    restart: unless-stopped
    shm_size: "1g"
    env_file:
      - .env
    environment:
      - CRAWL4AI_API_TOKEN=${CRAWL4AI_API_TOKEN}
    networks:
      - traefik-proxy
    labels:
      - traefik.enable=true

      ## Router 1: Dashboard/Playground → BasicAuth
      ## Łapie WSZYSTKO co NIE jest API endpointem
      - traefik.http.routers.crawl4ai-web.rule=Host(`DOMAIN`) && !PathPrefix(`/crawl`) && !PathPrefix(`/mcp`) && !PathPrefix(`/health`) && !PathPrefix(`/md`)
      - traefik.http.routers.crawl4ai-web.tls=true
      - traefik.http.routers.crawl4ai-web.entrypoints=websecure
      - traefik.http.routers.crawl4ai-web.tls.certresolver=CERT_RESOLVER
      - traefik.http.routers.crawl4ai-web.middlewares=crawl4ai-auth
      - "traefik.http.middlewares.crawl4ai-auth.basicauth.users=USER:ESCAPED_HASH"

      ## Router 2: API + MCP → BEZ BasicAuth (app chroni tokenem)
      ## Łapie endpointy API: /crawl, /mcp, /health, /md
      - traefik.http.routers.crawl4ai-api.rule=Host(`DOMAIN`) && (PathPrefix(`/crawl`) || PathPrefix(`/mcp`) || PathPrefix(`/health`) || PathPrefix(`/md`))
      - traefik.http.routers.crawl4ai-api.tls=true
      - traefik.http.routers.crawl4ai-api.entrypoints=websecure
      - traefik.http.routers.crawl4ai-api.tls.certresolver=CERT_RESOLVER

      ## Shared service (oba routery → ten sam kontener, port 11235)
      - traefik.http.services.crawl4ai.loadbalancer.server.port=11235
      ## KRYTYCZNE: flushInterval=-1 wyłącza buforowanie odpowiedzi.
      ## Bez tego Traefik buforuje SSE stream i MCP sesja umiera po ~2 min
      ## z błędem "Could not find session".
      - traefik.http.services.crawl4ai.loadbalancer.responseForwarding.flushInterval=-1

networks:
  traefik-proxy:
    external: true
```

**Zamień placeholdery** na realne wartości przed zapisem:
- `DOMAIN` → subdomena (np. `crawl4ai.example.com`)
- `CERT_RESOLVER` → nazwa z Fazy 1 (np. `letsencrypt`)
- `USER:ESCAPED_HASH` → username i hash z `$` zamienionymi na `$$`

### 3.2 Deploy

```bash
ssh -i KLUCZ root@IP "cd /root/crawl4ai && docker compose up -d"
```

### 3.3 Sprawdź logi startu (poczekaj 15s na Chromium)

```bash
ssh -i KLUCZ root@IP "sleep 15 && docker logs crawl4ai --tail 30"
```

Szukaj w logach:
- `Crawl4AI API server is ready` — sukces
- `ChromiumBrowser initialized` — Chromium gotowy
- Błędy OOM / crash → patrz Troubleshooting

### 3.4 Status card
```
╔══════════════════════════════════════╗
║        DEPLOY                       ║
╠══════════════════════════════════════╣
║ Compose:      /root/crawl4ai/       ║
║ Container:    crawl4ai              ║
║ Status:       running / ❌          ║
║ Image:        unclecode/crawl4ai    ║
║ Network:      traefik-proxy         ║
╚══════════════════════════════════════╝
```

---

## Faza 4: Weryfikacja (6 checkpointów)

Wykonaj WSZYSTKIE testy. Nie pomijaj żadnego.

### 4.1 Kontener działa
```bash
ssh -i KLUCZ root@IP "docker ps --filter name=crawl4ai --format '{{.Names}} {{.Status}} {{.Ports}}'"
```
Oczekiwany wynik: `crawl4ai Up X minutes`

### 4.2 Health endpoint
```bash
ssh -i KLUCZ root@IP "curl -s -o /dev/null -w '%{http_code}' -H 'Authorization: Bearer TOKEN' https://DOMAIN/health"
```
Oczekiwany wynik: `200`

Jeśli nie działa — poczekaj 30s (SSL cert może się jeszcze wydawać) i spróbuj ponownie.

### 4.3 SSL certyfikat
```bash
ssh -i KLUCZ root@IP "echo | openssl s_client -connect DOMAIN:443 -servername DOMAIN 2>/dev/null | openssl x509 -noout -subject -dates 2>/dev/null"
```
Oczekiwany wynik: subject z domeną, ważność ~90 dni. Jeśli brak certa → sprawdź DNS (`host DOMAIN` musi zwracać IP VPS-a).

### 4.4 Dashboard BasicAuth
```bash
# Bez auth → 401
ssh -i KLUCZ root@IP "curl -s -o /dev/null -w '%{http_code}' https://DOMAIN/"
# Z auth → 200
ssh -i KLUCZ root@IP "curl -s -o /dev/null -w '%{http_code}' -u 'USER:PASS' https://DOMAIN/"
```
Oczekiwany wynik: `401` bez auth, `200` z auth.

### 4.5 API Bearer token
```bash
ssh -i KLUCZ root@IP "curl -s -H 'Authorization: Bearer TOKEN' https://DOMAIN/crawl -X POST -H 'Content-Type: application/json' -d '{\"urls\":[\"https://example.com\"],\"crawler_config\":{\"word_count_threshold\":50}}' | head -c 500"
```
Oczekiwany wynik: JSON z crawl result (markdown content z example.com).

### 4.6 MCP SSE
```bash
ssh -i KLUCZ root@IP "curl -N -H 'Authorization: Bearer TOKEN' --max-time 5 https://DOMAIN/mcp/sse 2>/dev/null | head -5"
```
Oczekiwany wynik: `event: endpoint` + `data:` z session URL.

### 4.7 Zbiorczy status card

```
╔══════════════════════════════════════════╗
║        VERIFICATION                      ║
╠══════════════════════════════════════════╣
║ 1. Container running:    ✅ / ❌         ║
║ 2. Health endpoint:      ✅ / ❌         ║
║ 3. SSL certificate:      ✅ / ❌         ║
║ 4. Dashboard BasicAuth:  ✅ / ❌         ║
║ 5. API Bearer token:     ✅ / ❌         ║
║ 6. MCP SSE stream:       ✅ / ❌         ║
╠══════════════════════════════════════════╣
║ RESULT: ALL PASSED / X FAILED            ║
╚══════════════════════════════════════════╝
```

Jeśli cokolwiek failed → diagnozuj i napraw ZANIM przejdziesz dalej. Patrz sekcja Troubleshooting.

---

## Faza 5: MCP Config (lokalna maszyna)

Wygeneruj plik `.mcp.json` w **lokalnym katalogu projektu** (nie na VPS!):

```json
{
  "mcpServers": {
    "crawl4ai": {
      "type": "sse",
      "url": "https://DOMAIN/mcp/sse",
      "headers": {
        "Authorization": "Bearer TOKEN"
      }
    }
  }
}
```

Powiedz użytkownikowi:
1. Plik `.mcp.json` zapisany w bieżącym katalogu
2. W Claude Code wpisz `/mcp` → zrestartuj połączenie `crawl4ai`
3. Przetestuj: spróbuj użyć narzędzia `mcp__crawl4ai__md` na dowolnym URL

---

## Faza 6: Podsumowanie

Pokaż PEŁNE podsumowanie. **NIE używaj ramek ASCII z bocznymi krawędziami** (║) — URL-e i tokeny mają różną długość i ramka się rozjeżdża w terminalu. Użyj tego formatu:

```
════════════════════════════════════════
  CRAWL4AI — SETUP COMPLETE
════════════════════════════════════════

  Dashboard:  https://DOMAIN/
  Login:      USER / PASS

  API:        https://DOMAIN/crawl
  MCP:        https://DOMAIN/mcp/sse
  Token:      TOKEN

  Pliki na VPS:
    /root/crawl4ai/docker-compose.yml
    /root/crawl4ai/.env

  Plik lokalny:
    .mcp.json (w bieżącym katalogu)

════════════════════════════════════════
  ⚠️  ZAPISZ TE DANE W BEZPIECZNYM MIEJSCU!
════════════════════════════════════════
```

### Aktualizacja Crawl4AI
```bash
ssh -i KLUCZ root@IP "cd /root/crawl4ai && docker compose pull && docker compose up -d"
```

---

## Troubleshooting

Gdy coś nie działa — sprawdź tu zanim zaczniesz googlać.

| Problem | Przyczyna | Fix |
|---------|-----------|-----|
| API zwraca 401 mimo Bearer token | BasicAuth przechwytuje header `Authorization` | Sprawdź dual-router: endpointy API (`/crawl`, `/mcp`, `/health`, `/md`) muszą być na routerze BEZ BasicAuth middleware |
| MCP "Could not find session" po ~2 min | Traefik buforuje SSE responses | Sprawdź label `flushInterval=-1` na service crawl4ai |
| BasicAuth hasło nie działa w przeglądarce (ale z curl OK) | Bash history expansion zepsuła hash (znak `!`) | Przelicz hash: `printf '%s' 'HASLO' \| openssl passwd -apr1 -stdin`. Nie przekazuj haseł z `!` jako argument CLI |
| SSL cert nie wydany (curl: certificate problem) | DNS nie wskazuje na VPS | Sprawdź: `host DOMAIN` musi zwracać IP VPS-a. Po poprawce DNS poczekaj ~60s |
| Crawl4AI OOM crash / restart loop | Za mało shared memory dla Chromium | Zwiększ `shm_size` do `2g` w docker-compose.yml |
| `docker compose up` error: network not found | Traefik nie działa / network nie istnieje | Uruchom najpierw Traefik przez Hostinger Docker Manager |
| Dashboard ładuje się wolno / timeout | Crawl4AI jeszcze startuje (Chromium init) | Poczekaj 30-60s po `docker compose up`. Sprawdź logi: `docker logs crawl4ai` |
| `$` w haśle BasicAuth nie escape'owane | Docker Compose interpretuje `$` jako zmienną | Każdy `$` w hashu zamień na `$$` w labels docker-compose.yml |

### Diagnostyka ogólna
```bash
# Logi Crawl4AI
ssh -i KLUCZ root@IP "docker logs crawl4ai --tail 50"

# Logi Traefik (routing issues)
ssh -i KLUCZ root@IP "docker logs traefik --tail 50 2>&1 | grep crawl4ai"

# Stan sieci
ssh -i KLUCZ root@IP "docker network inspect traefik-proxy --format '{{range .Containers}}{{.Name}} {{end}}'"
```

## Rollback

Jeśli trzeba cofnąć WSZYSTKO:
```bash
ssh -i KLUCZ root@IP "cd /root/crawl4ai && docker compose down -v && rm -rf /root/crawl4ai"
```
Traefik zostaje nietknięty (osobny projekt).
