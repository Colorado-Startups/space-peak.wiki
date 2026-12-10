<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.2/dist/crests/space-peak-512.png" alt="Space Peak crest: a griffin" width="96">

# Space Peak Wiki

```mermaid
flowchart LR
  DATA["data/ and 02_substance/<br/>claims register"] --> ASTRO["Astro 7 static build<br/>+ Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> DATA
  ASTRO --> WB["Cloudflare Workers Builds"]
  WB --> SP["spacepeak.co"]
  SP --> NET["#2 of 6 Colorado Startups Places"]
```

[![Space Peak map](https://coloradostartups.org/maps/space-peak.svg)](https://coloradostartups.org/regions/space-peak/)

## 📊 KPIs & Rank (`#2 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://spacepeak.co`](https://spacepeak.co) (live HTTP 200) | Cloudflare Worker |
| Place Loop Cities | Colorado Springs, Fountain (`89 sq mi`, `0.94x` SV) | `website/data/geo` |
| Brand Towns | Colorado Springs, Manitou Springs | Brand `v5.0.0-rc.2` |
| Baseline 4-Way Tally | `7` Startups · `2` Investors · `5` Events · `36` Resources (`50` total) | `coloradostartups.org` |
| MCP Endpoint | `https://spacepeak.co/mcp` (Stateless Streamable HTTP) | `site/worker/mcp.ts` |

## 🧭 Architecture & Anchors

| Layer | State |
|---|---|
| Facts | `data/` + `02_substance/claims_register.md` |
| Build & Worker | Astro 7 static site + `site/worker/mcp.ts` (`run_worker_first: ["/mcp"]`) |
| Upstream Sync | `.github/workflows/sync-cs-data.yml` (daily read-only check -> deduplicated issue) |

## 🔒 DNS and Security Posture

| Control | State |
|---|---|
| Redirect and edge | `www` 308, RUM off per `#294` |
| DNSSEC | `active` |
| Null DKIM | `*._domainkey` live via `#299` |
| Registrar | `email_verified: true` |

## 🎯 Issues & Project Board (`#11`)

| Priority | Item | State |
|---|---|---|
| `In Progress` | `#300` | Wave 4A: Brand `v5.0.0-rc.2` tokens + `space_peak_map.py` commit + `#N of 6` badge + 3 `.well-known` files |
| `In Progress` | `#298` | Sync retired region CSS tokens to Brand `v5.0.0-rc.2` |
| `Done` | `#301` | W3-B: `sync-cs-data.yml` issue-handoff workflow |
| `Done` | `#299` | Null DKIM `*._domainkey` live |
| Board | [`Project #11`](https://github.com/orgs/Colorado-Startups/projects/11) | Complete history & backlog |
