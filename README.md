# Crawl4AI VPS Setup — CLAUDE.md

Instrukcje dla Claude Code do automatycznego postawienia **Crawl4AI** (self-hosted web scraper z MCP) na VPS z Traefikiem.

Dwie wersje — wybierz tę, której potrzebujesz:

| Plik | Co stawia |
|------|-----------|
| `CLAUDE.md` | Crawl4AI (scraper + MCP) |
| `CLAUDE-n8n.md` | Crawl4AI + n8n (scraper + workflow automation) |

## Wymagania

- VPS z Dockerem i Docker Compose
- Traefik uruchomiony jako reverse proxy (z siecią `traefik-proxy` i auto-SSL przez Let's Encrypt)
- Claude Code z włączonym Bash tool
- Domena z DNS wskazującym na VPS

> Testowane na Hostinger VPS z Traefik postawionym przez Docker Manager, ale zadziała na każdym VPS z tym setupem.

## Jak użyć

1. Skopiuj wybrany plik (`CLAUDE.md` lub `CLAUDE-n8n.md`) do katalogu swojego projektu
2. Otwórz Claude Code w tym katalogu
3. Napisz: **"postaw crawl4ai"** — Claude przeczyta CLAUDE.md i poprowadzi Cię przez cały setup

Claude zapyta o:
- IP VPS
- Subdomeny (np. `crawl4ai.twojadomena.com`)
- Login do dashboardu (default: `admin`)
- Hasło root do VPS (tylko jeśli nie masz klucza SSH — jednorazowo)

Resztę (tokeny, hashe, pliki konfiguracyjne) generuje automatycznie.

## Co robi

**Fazy wspólne:**
- Faza 0 — SSH key setup (bez hasła przy kolejnych połączeniach)
- Faza 1 — assessment VPS (Docker, Traefik, zasoby)
- Faza 2 — generowanie credentials (API token, BasicAuth hash, klucze szyfrowania)

**Crawl4AI:**
- Faza 3 — deploy z dual-router Traefik (BasicAuth dla dashboardu, Bearer token dla API/MCP)
- Faza 4 — weryfikacja (6 checkpointów: health, SSL, auth, API, MCP SSE)
- Faza 5 — generowanie `.mcp.json` do podłączenia w Claude Code

**+ n8n (wersja CLAUDE-n8n.md):**
- Faza 4 — deploy n8n (prosta konfiguracja, wbudowana auth)
- Faza 5 — weryfikacja obu serwisów (9 checkpointów)
- Faza 6 — `.mcp.json` dla Crawl4AI

## Po instalacji

Crawl4AI podłączasz do Claude Code przez `.mcp.json`:

```json
{
  "mcpServers": {
    "crawl4ai": {
      "type": "sse",
      "url": "https://twoja-domena.com/mcp/sse",
      "headers": {
        "Authorization": "Bearer TWOJ_TOKEN"
      }
    }
  }
}
```

## Znane gotchas

- **Dual-router pattern** — Traefik BasicAuth i Bearer token oba używają headera `Authorization`. Bez dwóch osobnych routerów API nie działa. Rozwiązane w konfiguracji.
- **flushInterval=-1** — bez tego Traefik buforuje SSE stream i MCP sesja umiera po ~2 min z błędem "Could not find session".
- **Hasła bez znaków specjalnych** — bash history expansion przez SSH psuje hashe z `!`. Skrypt generuje bezpieczne hasła alfanumeryczne.
- **`$$` w docker-compose** — każdy `$` w BasicAuth hashu musi być zdublowany.

Pełna tabela troubleshooting w każdym pliku CLAUDE.md.

## Bezpieczeństwo

Setup stosuje **dual-auth** — dwie niezależne warstwy zabezpieczeń:

| Interfejs | Zabezpieczenie | Warstwa |
|-----------|---------------|---------|
| Dashboard/Playground (przeglądarka) | BasicAuth (login + hasło) | Traefik middleware |
| API + MCP (`/crawl`, `/mcp`, `/health`, `/md`) | Bearer token (`CRAWL4AI_API_TOKEN`) | Aplikacja Crawl4AI |

**Jak to działa:** Traefik kieruje ruch do dwóch osobnych routerów. Dashboard wymaga BasicAuth (Traefik blokuje bez loginu). Endpointy API nie mają BasicAuth (bo Traefik przechwytuje header `Authorization` i Bearer by nie przeszedł) — zamiast tego aplikacja Crawl4AI sama sprawdza Bearer token. Bez tokena → `401 Unauthorized`.

Token jest generowany automatycznie w Fazie 2 (`openssl rand -hex 32`), zapisywany w `.env` na VPS i przekazywany do kontenera jako zmienna środowiskowa `CRAWL4AI_API_TOKEN`. Ten sam token trafia do `.mcp.json` w headerze `Authorization: Bearer ...`.

> **Uwaga:** Ruch API przechodzi przez Traefik do kontenera bez filtrowania na poziomie proxy — to aplikacja odrzuca nieautoryzowane requesty. To standardowy pattern (tak działa każde API z Bearer auth), ale jeśli chcesz dodatkową warstwę "defense in depth", możesz dodać Traefik [ForwardAuth](https://doc.traefik.io/traefik/middlewares/http/forwardauth/) middleware.
