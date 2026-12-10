<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/space-peak-512.png" alt="Space Peak crest: a griffin" width="96">

# Space Peak Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DATA["data/ and 02_substance/<br/>claims register"] --> ASTRO["Astro 7 static site<br/>+ Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> DATA
  ASTRO --> WB["Cloudflare Workers Builds<br/>(main deploy live)"]
  WB --> SP["spacepeak.co<br/>HTTP/2 200"]
  SP --> NET["#2 of 6 Colorado Startups Places"]
```

[![Space Peak map](https://coloradostartups.org/maps/space-peak.svg)](https://coloradostartups.org/regions/space-peak/)

## 📊 KPIs & Live Rank (`#2 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://spacepeak.co`](https://spacepeak.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `89 sq mi` (`0.94x` SV, `22.7 mi` span, `5` roads: `I-25 · Interquest Pkwy · Powers Blvd · Mesa Ridge Pkwy · US-85`) | `website#224` / `space-peak#303` |
| Loop Cities | Colorado Springs, Fountain (`Brand` towns: Colorado Springs, Manitou Springs) | `data/cs-regions.json` |
| 4-Way Tally | `7` Startups · `2` Investors · `11` Events · `36` Resources (`56` score) | Live `cs-regions.json` |
| MCP & Discovery | [`spacepeak.co/mcp`](https://spacepeak.co/mcp) (11 tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `site/worker/mcp.ts` |

## 🧭 Architecture & Anchors

| Layer | State |
|---|---|
| Facts | `data/` + `02_substance/claims_register.md` |
| Build & Worker | Astro 7 static site + `site/worker/mcp.ts` (`run_worker_first: ["/mcp"]`) |
| Upstream Sync | `.github/workflows/sync-cs-data.yml` (daily read-only check -> deduplicated issue) |

## 🔒 DNS & Security Posture

| Control | State |
|---|---|
| Redirect and edge | `$0` Free Cloudflare zone, `www` 308 -> apex, RUM off per `#294` |
| DNSSEC | `active` (`DS 2371 13 2` verified on `1.1.1.1`) |
| Mail & Registrar | Null MX `0 .`, SPF `-all`, strict DMARC, Null DKIM `*._domainkey` live (`#299`), `email_verified: true` |

## 🎯 Project Board (`#11`)

| Priority | Status | Item | Scope |
|---|---|---|---|
| `P1` | `Next` | `Brand v5 final pin` | Final `Brand v5.0.0` release pin + cross-section painting hold |
| `P2` | `Ideas` | `One-core Quality build` · `Admin readings age` | Infrastructure & telemetry hygiene |
| `P3` | `Ideas` | `Resolve estimates` · `Org pages` · `Domain renewal` · `Profile cache` · `Code Quality off` | Backlog ideas |
| `P1` | `Done` | [`#303`](https://github.com/Colorado-Startups/space-peak/pull/303), [`#302`](https://github.com/Colorado-Startups/space-peak/pull/302), [`#301`](https://github.com/Colorado-Startups/space-peak/pull/301), [`#299`](https://github.com/Colorado-Startups/space-peak/issues/299) | Live `spacepeak.co` launch + `<= 8` road sync + Null DKIM + `sync-cs-data.yml` |
| Board | Live | [`Project #11`](https://github.com/orgs/Colorado-Startups/projects/11) | Complete prioritized backlog (`61` items) |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Space Peak` ranked live #1 to #6 on `coloradostartups.org` (`website#234`, `ce462ef`) | [`Project #11`](https://github.com/orgs/Colorado-Startups/projects/11) |
| Co-Brand & Site | `spacepeak.co` synchronized with `/regions/space-peak/` | [Issues](https://github.com/Colorado-Startups/space-peak/issues) |
