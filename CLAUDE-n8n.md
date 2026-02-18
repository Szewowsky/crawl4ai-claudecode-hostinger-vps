# Crawl4AI + n8n — VPS Setup

Jesteś Claude Code. Twoje zadanie: postawić **Crawl4AI** (web scraper z MCP) i **n8n** (workflow automation) na VPS gdzie Traefik już działa.

## Architektura

```
Browser/Claude Code → Traefik (już działa, porty 80/443, auto-SSL)
                          ├── crawl4ai.example.com → Crawl4AI (scraper + MCP)
                          └── n8n.example.com      → n8n (workflow automation)
```

- **Traefik** — reverse proxy z auto-SSL (Let's Encrypt). Postawiony przez Hostinger Docker Manager. Nasłuchuje na portach 80/443, robi HTTP→HTTPS redirect.
- **Crawl4AI** — self-hosted scraper z API REST + MCP (SSE transport). Chromium w Dockerze.
- **n8n** — workflow automation. Własna autentykacja (email/hasło przy pierwszym uruchomieniu). Webhooki dostępne publicznie (n8n generuje unikalne URL-e).
- **Sieć** — `traefik-proxy` (external Docker network, już istnieje). Oba serwisy dołączają do niej.

Każdy serwis ma **osobny katalog i docker-compose.yml** — niezależny lifecycle (restart jednego nie rusza drugiego).

### Crawl4AI: Dual-auth (kluczowe!)

Crawl4AI ma dwa interfejsy:
- **Dashboard/Playground** (przeglądarka) → chroniony BasicAuth w Traefik
- **API + MCP** (endpointy `/crawl`, `/mcp`, `/health`, `/md`) → chroniony Bearer tokenem w aplikacji

Problem: Traefik BasicAuth i Bearer oba używają headera `Authorization`. BasicAuth przechwytuje Bearer → API nie działa.

Rozwiązanie: **Dual-router pattern** — dwa routery Traefik na tym samym serwisie, z różnym path matching. Szczegóły w Fazie 3.

### n8n: Prosta konfiguracja

n8n ma wbudowaną autentykację (email + hasło ustawiane przy pierwszym logowaniu). Nie potrzebuje BasicAuth w Traefik. Jeden router, jeden certresolver — gotowe.

## Styl pracy

- **Język:** Polski
- **Announce before acting:** Zawsze powiedz CO robisz ZANIM wykonasz komendę
- **Status cards:** Po każdej fazie pokaż podsumowanie. Ramki ASCII (╔║╚) OK dla krótkich wartości. Gdy wartości są długie (URL-e, tokeny, hashe) — użyj poziomych linii (════) bez bocznych krawędzi, bo się rozjeżdżają w terminalu.
- **Fazy:** Realizuj po kolei. Nie przeskakuj.
- **Błędy:** Diagnozuj, napraw, pokaż co poszło nie tak. Nie idź dalej z broken state.

## Inputs

Na samym starcie zapytaj o WSZYSTKO naraz (jedno pytanie, nie pięć osobnych):

| Input | Opis | Default |
|-------|------|---------|
| IP VPS | Adres IP serwera | — |
| Subdomena Crawl4AI | Domena dla scrapera (np. `crawl4ai.example.com`) | — |
| Subdomena n8n | Domena dla n8n (np. `n8n.example.com`) | — |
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
```bash
ssh -i KLUCZ root@IP "
echo '=== Docker ===' && docker --version && docker compose version &&
echo '=== Traefik ===' && docker ps --filter name=traefik --format '{{.Names}} {{.Status}}' &&
echo '=== Network ===' && docker network ls --filter name=traefik-proxy --format '{{.Name}}' &&
echo '=== Existing Crawl4AI ===' && docker ps -a --filter name=crawl4ai --format '{{.Names}} {{.Status}}' &&
echo '=== Existing n8n ===' && docker ps -a --filter name=n8n --format '{{.Names}} {{.Status}}' &&
echo '=== Ports ===' && ss -tlnp | grep -E ':80|:443' &&
echo '=== Resources ===' && free -h | head -2 && df -h / | tail -1 &&
echo '=== Cert Resolver ===' && docker inspect \$(docker ps --filter name=traefik -q) --format '{{json .Args}}' 2>/dev/null | tr ',' '\n' | grep -i certresolver
"
```

### 1.3 Istniejące kontenery?

Jeśli assessment wykrył kontener `crawl4ai` lub `n8n` (running lub stopped) → **STOP i zapytaj użytkownika:**

"Na serwerze znalazłem istniejące kontenery: [lista]. Co robimy?"
- **Usuń i postaw od nowa** — usunę stare kontenery i postawię nowe z prawidłową konfiguracją
- **Przerwij** — nie ruszam tego co jest

Jeśli użytkownik wybierze usunięcie:
```bash
ssh -i KLUCZ root@IP "docker stop crawl4ai n8n 2>/dev/null; docker rm crawl4ai n8n 2>/dev/null; echo 'Old containers removed'"
```
Sprawdź też czy są stare katalogi `/root/crawl4ai/` lub `/root/n8n/` — jeśli tak, zapytaj czy usunąć.

### 1.4 Status card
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
║ Existing n8n:     brak / ZNALEZIONY ║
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
- Brak istniejących kontenerów (lub użytkownik potwierdził usunięcie)
- Min. 2 GB RAM free (Crawl4AI + n8n), 10 GB disk free

Jeśli Traefik NIE działa → STOP. Powiedz: "Traefik musi działać zanim postawimy serwisy. Wróć do Hostinger Docker Manager i uruchom Traefik."

**WAŻNE:** Zapamiętaj nazwę cert resolvera (prawdopodobnie `letsencrypt`). Użyjesz jej w Fazie 3 i 4.

---

## Faza 2: Generowanie credentials

Wszystko generujesz na VPS (tam jest openssl).

### 2.1 Crawl4AI: API Token
```bash
ssh -i KLUCZ root@IP "openssl rand -hex 32"
```
Zapisz wynik — to będzie `CRAWL4AI_API_TOKEN`.

### 2.2 Crawl4AI: BasicAuth password + hash

**KRYTYCZNE:** Generuj hasło BEZ znaków specjalnych (!, $, #, &, `, \). Znaki specjalne powodują problemy z bash history expansion przez SSH.

```bash
ssh -i KLUCZ root@IP "
PASS=\$(openssl rand -base64 15 | tr -dc 'a-zA-Z0-9' | head -c 20)
echo \"Password: \$PASS\"
HASH=\$(printf '%s' \"\$PASS\" | openssl passwd -apr1 -stdin)
echo \"Hash: \$HASH\"
"
```

**Dlaczego `printf` + stdin?**
Bash history expansion zamienia `!` na poprzednią komendę nawet w single quotes przez SSH. `htpasswd -nb user 'haslo!'` generuje hash dla `haslo\!` zamiast `haslo!`. Hasło działa z curl na VPS, ale nie z przeglądarki. Stdin omija ten problem.

### 2.3 n8n: Encryption key
```bash
ssh -i KLUCZ root@IP "openssl rand -hex 16"
```
n8n używa tego klucza do szyfrowania credentials w bazie. Bez stałego klucza — po restarcie kontenera wszystkie zapisane credentials (API keys, loginy) stają się nieczytelne.

### 2.4 Zapisz credentials na VPS

Dwa osobne katalogi, dwa osobne `.env`:

```bash
ssh -i KLUCZ root@IP "
mkdir -p /root/crawl4ai /root/n8n

cat > /root/crawl4ai/.env << 'ENVEOF'
CRAWL4AI_API_TOKEN=WSTAW_TOKEN
CRAWL4AI_DOMAIN=WSTAW_DOMENE_CRAWL4AI
BASIC_AUTH_USER=WSTAW_USERA
BASIC_AUTH_PASS=WSTAW_HASLO_PLAINTEXT
BASIC_AUTH_HASH=WSTAW_HASH
ENVEOF

cat > /root/n8n/.env << 'ENVEOF'
N8N_HOST=WSTAW_DOMENE_N8N
N8N_PROTOCOL=https
N8N_PORT=5678
WEBHOOK_URL=https://WSTAW_DOMENE_N8N/
N8N_ENCRYPTION_KEY=WSTAW_ENCRYPTION_KEY
N8N_SECURE_COOKIE=true
GENERIC_TIMEZONE=Europe/Warsaw
ENVEOF
"
```

### 2.5 Status card
```
╔══════════════════════════════════════════╗
║        CREDENTIALS                      ║
╠══════════════════════════════════════════╣
║ CRAWL4AI                                ║
║   API Token:    fd9d4d...  (64 chars)   ║
║   BasicAuth:    admin / XxYyZz...       ║
║   Hash:         $apr1$...               ║
║   .env:         /root/crawl4ai/.env     ║
╠══════════════════════════════════════════╣
║ N8N                                     ║
║   Encryption:   a1b2c3...  (32 chars)   ║
║   .env:         /root/n8n/.env          ║
║   (login ustawisz przy pierwszym        ║
║    otwarciu w przeglądarce)             ║
╚══════════════════════════════════════════╝
```

---

## Faza 3: Deploy Crawl4AI

### 3.1 Generuj docker-compose.yml

Stwórz plik `/root/crawl4ai/docker-compose.yml`:

**Zamień placeholdery PRZED zapisem:**
- `DOMAIN` → subdomena Crawl4AI
- `CERT_RESOLVER` → nazwa cert resolvera z Fazy 1 (np. `letsencrypt`)
- `USER:ESCAPED_HASH` → username i hash z każdym `$` zamienionym na `$$`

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

### 3.2 Deploy
```bash
ssh -i KLUCZ root@IP "cd /root/crawl4ai && docker compose up -d"
```

### 3.3 Sprawdź logi startu (poczekaj 15s na Chromium)
```bash
ssh -i KLUCZ root@IP "sleep 15 && docker logs crawl4ai --tail 30"
```
Szukaj: `Crawl4AI API server is ready` + `ChromiumBrowser initialized`

### 3.4 Status card
```
╔══════════════════════════════════════╗
║        CRAWL4AI DEPLOY              ║
╠══════════════════════════════════════╣
║ Compose:      /root/crawl4ai/       ║
║ Container:    crawl4ai              ║
║ Status:       running / ❌          ║
║ Network:      traefik-proxy         ║
╚══════════════════════════════════════╝
```

---

## Faza 4: Deploy n8n

### 4.1 Generuj docker-compose.yml

Stwórz plik `/root/n8n/docker-compose.yml`:

**Zamień placeholdery PRZED zapisem:**
- `DOMAIN` → subdomena n8n
- `CERT_RESOLVER` → nazwa cert resolvera z Fazy 1 (np. `letsencrypt`)

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - n8n_data:/home/node/.n8n
    networks:
      - traefik-proxy
    labels:
      - traefik.enable=true
      - traefik.http.routers.n8n.rule=Host(`DOMAIN`)
      - traefik.http.routers.n8n.tls=true
      - traefik.http.routers.n8n.entrypoints=websecure
      - traefik.http.routers.n8n.tls.certresolver=CERT_RESOLVER
      - traefik.http.services.n8n.loadbalancer.server.port=5678

volumes:
  n8n_data:

networks:
  traefik-proxy:
    external: true
```

**Dlaczego n8n jest prostszy niż Crawl4AI?**
- n8n ma wbudowaną autentykację (email + hasło przy pierwszym logowaniu) — nie potrzebuje BasicAuth w Traefik
- Webhooki mają unikalne URL-e generowane przez n8n — mogą być publiczne
- Jeden router, zero middleware — just works

### 4.2 Deploy
```bash
ssh -i KLUCZ root@IP "cd /root/n8n && docker compose up -d"
```

### 4.3 Sprawdź logi startu
```bash
ssh -i KLUCZ root@IP "sleep 10 && docker logs n8n --tail 20"
```
Szukaj: `n8n ready on` lub `Editor is now accessible via`

### 4.4 Status card
```
╔══════════════════════════════════════╗
║        N8N DEPLOY                   ║
╠══════════════════════════════════════╣
║ Compose:      /root/n8n/            ║
║ Container:    n8n                   ║
║ Status:       running / ❌          ║
║ Network:      traefik-proxy         ║
║ Data volume:  n8n_data              ║
╚══════════════════════════════════════╝
```

---

## Faza 5: Weryfikacja (9 checkpointów)

Wykonaj WSZYSTKIE testy. Nie pomijaj żadnego.

### CRAWL4AI (6 testów)

#### 5.1 Kontener działa
```bash
ssh -i KLUCZ root@IP "docker ps --filter name=crawl4ai --format '{{.Names}} {{.Status}}'"
```

#### 5.2 Health endpoint
```bash
ssh -i KLUCZ root@IP "curl -s -o /dev/null -w '%{http_code}' -H 'Authorization: Bearer TOKEN' https://CRAWL4AI_DOMAIN/health"
```
Oczekiwany: `200`. Jeśli nie — poczekaj 30s (SSL cert) i spróbuj ponownie.

#### 5.3 SSL certyfikat
```bash
ssh -i KLUCZ root@IP "echo | openssl s_client -connect CRAWL4AI_DOMAIN:443 -servername CRAWL4AI_DOMAIN 2>/dev/null | openssl x509 -noout -subject -dates 2>/dev/null"
```

#### 5.4 Dashboard BasicAuth
```bash
# Bez auth → 401
ssh -i KLUCZ root@IP "curl -s -o /dev/null -w '%{http_code}' https://CRAWL4AI_DOMAIN/"
# Z auth → 200
ssh -i KLUCZ root@IP "curl -s -o /dev/null -w '%{http_code}' -u 'USER:PASS' https://CRAWL4AI_DOMAIN/"
```

#### 5.5 API Bearer token
```bash
ssh -i KLUCZ root@IP "curl -s -H 'Authorization: Bearer TOKEN' https://CRAWL4AI_DOMAIN/crawl -X POST -H 'Content-Type: application/json' -d '{\"urls\":[\"https://example.com\"],\"crawler_config\":{\"word_count_threshold\":50}}' | head -c 500"
```

#### 5.6 MCP SSE
```bash
ssh -i KLUCZ root@IP "curl -N -H 'Authorization: Bearer TOKEN' --max-time 5 https://CRAWL4AI_DOMAIN/mcp/sse 2>/dev/null | head -5"
```
Oczekiwany: `event: endpoint` + `data:` z session URL.

### N8N (3 testy)

#### 5.7 Kontener działa
```bash
ssh -i KLUCZ root@IP "docker ps --filter name=n8n --format '{{.Names}} {{.Status}}'"
```

#### 5.8 SSL + HTTP response
```bash
ssh -i KLUCZ root@IP "curl -s -o /dev/null -w '%{http_code}' https://N8N_DOMAIN/"
```
Oczekiwany: `200` (strona logowania n8n).

#### 5.9 SSL certyfikat
```bash
ssh -i KLUCZ root@IP "echo | openssl s_client -connect N8N_DOMAIN:443 -servername N8N_DOMAIN 2>/dev/null | openssl x509 -noout -subject -dates 2>/dev/null"
```

### 5.10 Zbiorczy status card

```
╔══════════════════════════════════════════╗
║        VERIFICATION                      ║
╠══════════════════════════════════════════╣
║ CRAWL4AI                                 ║
║   1. Container running:    ✅ / ❌       ║
║   2. Health endpoint:      ✅ / ❌       ║
║   3. SSL certificate:      ✅ / ❌       ║
║   4. Dashboard BasicAuth:  ✅ / ❌       ║
║   5. API Bearer token:     ✅ / ❌       ║
║   6. MCP SSE stream:       ✅ / ❌       ║
╠══════════════════════════════════════════╣
║ N8N                                      ║
║   7. Container running:    ✅ / ❌       ║
║   8. HTTPS response:       ✅ / ❌       ║
║   9. SSL certificate:      ✅ / ❌       ║
╠══════════════════════════════════════════╣
║ RESULT: ALL PASSED / X FAILED            ║
╚══════════════════════════════════════════╝
```

Jeśli cokolwiek failed → diagnozuj i napraw ZANIM przejdziesz dalej. Patrz sekcja Troubleshooting.

---

## Faza 6: MCP Config (lokalna maszyna)

Wygeneruj plik `.mcp.json` w **lokalnym katalogu projektu** (nie na VPS!):

```json
{
  "mcpServers": {
    "crawl4ai": {
      "type": "sse",
      "url": "https://CRAWL4AI_DOMAIN/mcp/sse",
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

**Uwaga:** n8n nie ma MCP — to narzędzie webowe, używasz go przez przeglądarkę na `https://N8N_DOMAIN/`.

---

## Faza 7: Podsumowanie

**NIE używaj ramek ASCII z bocznymi krawędziami** (║) — URL-e i tokeny mają różną długość i ramka się rozjeżdża w terminalu. Użyj tego formatu:

```
════════════════════════════════════════
  CRAWL4AI + N8N — SETUP COMPLETE
════════════════════════════════════════

  CRAWL4AI
    Dashboard:  https://CRAWL4AI_DOMAIN/
    Login:      USER / PASS
    API:        https://CRAWL4AI_DOMAIN/crawl
    MCP:        https://CRAWL4AI_DOMAIN/mcp/sse
    Token:      TOKEN

  N8N
    Panel:      https://N8N_DOMAIN/
    (ustaw email + hasło przy pierwszym logowaniu)
    Webhooks:   https://N8N_DOMAIN/webhook/...

  Pliki na VPS:
    /root/crawl4ai/docker-compose.yml + .env
    /root/n8n/docker-compose.yml + .env

  Plik lokalny:
    .mcp.json (Crawl4AI MCP config)

════════════════════════════════════════
  ⚠️  ZAPISZ TE DANE W BEZPIECZNYM MIEJSCU!
════════════════════════════════════════
```

### Aktualizacja serwisów
```bash
# Crawl4AI
ssh -i KLUCZ root@IP "cd /root/crawl4ai && docker compose pull && docker compose up -d"
# n8n
ssh -i KLUCZ root@IP "cd /root/n8n && docker compose pull && docker compose up -d"
```

### Pierwszy login do n8n

Po otwarciu `https://N8N_DOMAIN/` w przeglądarce:
1. Ustaw email + hasło (konto właściciela)
2. To jedyny sposób logowania — nie zgub tych danych
3. Webhooki działają od razu pod `https://N8N_DOMAIN/webhook/...`

---

## Troubleshooting

| Problem | Przyczyna | Fix |
|---------|-----------|-----|
| Crawl4AI API zwraca 401 mimo Bearer | BasicAuth przechwytuje `Authorization` header | Sprawdź dual-router: `/crawl`, `/mcp`, `/health`, `/md` muszą być na routerze BEZ BasicAuth |
| MCP "Could not find session" po ~2 min | Traefik buforuje SSE responses | Sprawdź label `flushInterval=-1` na service crawl4ai |
| BasicAuth hasło nie działa w przeglądarce | Bash history expansion zepsuła hash (`!`) | Przelicz hash: `printf '%s' 'HASLO' \| openssl passwd -apr1 -stdin` |
| SSL cert nie wydany | DNS nie wskazuje na VPS | `host DOMENA` musi zwracać IP VPS-a. Poczekaj ~60s po poprawce |
| Crawl4AI OOM crash | Za mało shared memory | Zwiększ `shm_size` do `2g` w docker-compose.yml |
| `docker compose up` error: network not found | Traefik nie działa | Uruchom Traefik przez Hostinger Docker Manager |
| `$` w haśle BasicAuth | Docker Compose interpretuje `$` | Każdy `$` w hashu zamień na `$$` w labels |
| n8n: "Encryption key changed" po restarcie | Brak stałego `N8N_ENCRYPTION_KEY` | Sprawdź `.env` — klucz musi być ten sam co przy pierwszym uruchomieniu |
| n8n: webhooki nie działają | Zły `WEBHOOK_URL` | Musi być `https://N8N_DOMAIN/` (z HTTPS, ze slashem na końcu) |
| n8n: "Bad gateway" | Kontener jeszcze startuje | Poczekaj 15-30s. Sprawdź: `docker logs n8n` |

### Diagnostyka ogólna
```bash
# Logi obu serwisów
ssh -i KLUCZ root@IP "docker logs crawl4ai --tail 30 && echo '---' && docker logs n8n --tail 30"

# Logi Traefik (routing)
ssh -i KLUCZ root@IP "docker logs traefik --tail 50 2>&1 | grep -E 'crawl4ai|n8n'"

# Stan sieci
ssh -i KLUCZ root@IP "docker network inspect traefik-proxy --format '{{range .Containers}}{{.Name}} {{end}}'"

# Zasoby
ssh -i KLUCZ root@IP "docker stats --no-stream"
```

## Rollback

```bash
# Usuń Crawl4AI (Traefik i n8n zostają)
ssh -i KLUCZ root@IP "cd /root/crawl4ai && docker compose down -v && rm -rf /root/crawl4ai"

# Usuń n8n (Traefik i Crawl4AI zostają)
ssh -i KLUCZ root@IP "cd /root/n8n && docker compose down -v && rm -rf /root/n8n"

# Usuń oba (Traefik zostaje)
ssh -i KLUCZ root@IP "cd /root/crawl4ai && docker compose down -v && cd /root/n8n && docker compose down -v && rm -rf /root/crawl4ai /root/n8n"
```
