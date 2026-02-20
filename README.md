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
- Faza 2 — generowanie credentials (BasicAuth hash, klucze szyfrowania)

**Crawl4AI:**
- Faza 3 — deploy z single-router Traefik (BasicAuth na wszystkie ścieżki)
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
        "Authorization": "Basic BASE64_Z_USER:PASS"
      }
    }
  }
}
```

## Znane gotchas

- **`CRAWL4AI_API_TOKEN` nie istnieje w v0.8.0** — zmienna środowiskowa `CRAWL4AI_API_TOKEN` nie jest obsługiwana w Crawl4AI v0.8.0+. JWT auth jest zepsuty z MCP bridge. Jedyne działające zabezpieczenie to BasicAuth na poziomie Traefik.
- **flushInterval=-1** — bez tego Traefik buforuje SSE stream i MCP sesja umiera po ~2 min z błędem "Could not find session".
- **Hasła bez znaków specjalnych** — bash history expansion przez SSH psuje hashe z `!`. Skrypt generuje bezpieczne hasła alfanumeryczne.
- **`$$` w docker-compose** — każdy `$` w BasicAuth hashu musi być zdublowany.

Pełna tabela troubleshooting w każdym pliku CLAUDE.md.

## Bezpieczeństwo

Setup stosuje **BasicAuth** na wszystkie ścieżki (single-router pattern):

| Interfejs | Zabezpieczenie | Warstwa |
|-----------|---------------|---------|
| Dashboard/Playground (przeglądarka) | BasicAuth (login + hasło) | Traefik middleware |
| API + MCP (`/crawl`, `/mcp`, `/health`, `/md`) | BasicAuth (ten sam login + hasło) | Traefik middleware |

**Jak to działa:** Traefik ma jeden router z BasicAuth middleware na całą domenę (`Host` rule). Zarówno dashboard, jak i API/MCP wymagają tych samych credentials. Klienty API (w tym `.mcp.json`) wysyłają header `Authorization: Basic base64(user:pass)`.

**Dlaczego nie Bearer token?** Zmienna `CRAWL4AI_API_TOKEN` nie istnieje w Crawl4AI v0.8.0. JWT auth w aplikacji jest zepsuty przy użyciu z MCP bridge. BasicAuth na poziomie Traefik to jedyny stabilny sposób zabezpieczenia — działa zarówno z przeglądarką, jak i z MCP/API.

Hasło jest generowane automatycznie w Fazie 2 (`openssl rand`), hashowane do formatu APR1 i zapisywane jako label w docker-compose.yml. Ten sam user:pass trafia do `.mcp.json` zakodowany w Base64.
