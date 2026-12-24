<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/space-peak-512.png" alt="Space Peak crest: a griffin" width="96">

# 🏔️ Space Peak Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DATA["data/ + 02_substance/<br/>30 Orgs · Claims Register"] --> ASTRO["Astro 7 Static Site<br/>+ Worker /mcp (11 tools)"]
  CS["coloradostartups.org<br/>daily sync-cs-data check"] -.-> DATA
  ASTRO --> WB["Cloudflare Workers Builds<br/>main deploy live"]
  WB --> SP["spacepeak.co<br/>HTTP/2 200 · 0 noindex"]
  SP --> NET["#3 of 6 Colorado Startups Places"]
```

[![Map of the Space Peak region loop](https://coloradostartups.org/maps/space-peak.svg)](https://coloradostartups.org/regions/space-peak/)

## 📊 KPIs & Live Rank (`#3 of 6`, `2026-12-14`)

| Metric | Value | Source |
| --- | --- | --- |
| Live Domain | [`https://spacepeak.co`](https://spacepeak.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `93 sq mi` (`0.98x` SV, `22.7 mi` span, `5` roads: `I-25 · Northgate Blvd · CO-83 · CO-21 · CO-16`) | [`website#259`](https://github.com/Colorado-Startups/website/pull/259) / [`#307`](https://github.com/Colorado-Startups/space-peak/pull/307) |
| Corner Cities & Orgs | `Colorado Springs`, `Fountain` · `30` verified orgs (`15` inside loop incl. Kratos, `15` nearby) | `data/cs-regions.json` & `data/orgs/` |
| 4-Way Tally (`2026-12-14`) | `7` Startups · `2` Investors · `13` Events · `36` Resources (`58` score, `#3 of 6`) · `1` Sponsor · `3` Mentors | Live [`cs-regions.json`](https://coloradostartups.org/data/cs-regions.json) via shared `region/` |
| Brand & MCP | Brand `v5.10.0` (Decision 147 Hero Agents, `01_doctrine/tokens.css` synced), [`spacepeak.co/mcp`](https://spacepeak.co/mcp) (`11` tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `Colorado-Startups/brand@v5.10.0` & `website@94fa1658` |
| Sibling Regions | Photon Mountain (`92 sq mi`), Fusion Canyon (`98`), Aero Plateau (`96`), Therma Mesa (`98`), Genome Basin (`76`) | [`coloradostartups.org/regions/`](https://coloradostartups.org/regions/) |

## 🧭 Work Routing

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  F["Features & Improvements"] --> B["Project #11<br/>2 Next · 6 Ideas · Done"]
  E["Bugs, Errors & Quick Fixes"] --> I["GitHub Issues<br/>1 Open (P1) · Closed"]
```

## 🎯 [Project Board #11](https://github.com/orgs/Colorado-Startups/projects/11) (`59` Items: `2` Next, `6` Ideas Above Done, `0` Bugs)

| # | Priority | Lane | Card | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | Brand `v5.4.0` release pin | Bump `brand.lock.json` from `v5.0.0-rc.3` to `v5.4.0` (`alpha.7` hold dropped in `#302`) |
| `2` | `P2` | `Next` | Region Games live feed and auto-PR sync | Upgrade daily `sync-cs-data.yml` to signed auto-PRs & local events/startups parity |
| `3` | `P2` | `Ideas` | A one-core Quality build | Reopens only if repo goes private or Bastion splits browser collect |
| `4` | `P2` | `Ideas` | Admin readings under a day old | Refresh `quality/data/local.json` admin readings or add tokenless CI route |
| `5` | `P3` | `Ideas` | Resolve each estimate when its answer is due | Track `Q-01` to `Q-05` resolution dates (`2031-01-31` to `2040-12-31`) |
| `6` | `P3` | `Ideas` | Organisation pages | Route per org if requested via Add-your-organisation issue |
| `7` | `P3` | `Ideas` | Domain renews `2027-11-16` | Cloudflare Registrar renewal check in `2027-10` |
| `8` | `P3` | `Ideas` | GitHub community profile cache | Weekly read of cached `insights.community_health_pct` (`87%`) |
| `Done` | `Done` | `History` | [Complete Board #11](https://github.com/orgs/Colorado-Startups/projects/11) | `51` shipped milestones & settled policies (`#307`, `#302`, `#301`, `#297`, launch `51` steps) |

## 🐛 [GitHub Issues](https://github.com/Colorado-Startups/space-peak/issues) (Bugs, Errors & Quick Fixes)

| # | Priority | Type | Issue | Fix |
| ---: | :---: | :---: | --- | --- |
| `1` | `P1` | `Bug` | [`#310`](https://github.com/Colorado-Startups/space-peak/issues/310) | Resolve `3` moderate `css-what` Dependabot alerts (`#6`, `#7`, `#8`) in `package-lock.json` |
| `Done` | `Closed` | `History` | [Closed issues](https://github.com/Colorado-Startups/space-peak/issues?q=is%3Aissue+is%3Aclosed) | `#308` (card SVGs/README), `#306` (93 sq mi loop), `#305`, `#304`, `#299` (DKIM), `#298`, `#294` |

## ✅ Shipped Milestones

| Milestone | PRs / Issues | Outcome |
| --- | --- | --- |
| Hero Agents Rename & `brand@v5.10.0` | [`PR #319`](https://github.com/Colorado-Startups/space-peak/pull/319) (`97de8ce`, Board `#11` `Done`) | Synced `01_doctrine/tokens.css` and `README.md` crest to `v5.10.0` (Decision 147); redeployed `spacepeak` Worker from `website@94fa1658` (`2026-12-24`) |
| Board Card SVGs & Sibling Links | [`PR #309`](https://github.com/Colorado-Startups/space-peak/pull/309) (`1017847`, closes `#308`) | Updated `docs/cards/cards.json` SVGs and trimmed `README.md` to `469` words with Wiki + `5` siblings |
| Smooth Space Peak Loop (`93 sq mi`) | [`PR #307`](https://github.com/Colorado-Startups/space-peak/pull/307) (`66ec98e`, closes `#306`) | Pinned [`website#259`](https://github.com/Colorado-Startups/website/pull/259) (`a5dfeb7`), rebuilt GeoJSON, moved Kratos to `area: loop`, synced `cs-regions.json` |
| Brand `v5.0.0-rc.3` & 11-Tool `/mcp` | [`PR #302`](https://github.com/Colorado-Startups/space-peak/pull/302) (closes `#298`, `#300`) | Live `cs-regions` KPI strip, 7-app `/ai/`, 11-tool `/mcp`, six-region tokens |
| Daily Hub Sync & Null DKIM | [`PR #301`](https://github.com/Colorado-Startups/space-peak/pull/301) · [`#299`](https://github.com/Colorado-Startups/space-peak/issues/299) | Added `sync-cs-data.yml` workflow and `*._domainkey` Null DKIM record |
| Zone Security, CodeQL & Docs | [`PR #296`](https://github.com/Colorado-Startups/space-peak/pull/296) · [`PR #297`](https://github.com/Colorado-Startups/space-peak/pull/297) | Recorded Cloudflare RUM off (`#294`), CodeQL on, live setup & Connector docs |
| Live `spacepeak.co` Launch | `#212` | Launched static Astro 7 site + Cloudflare Worker `/mcp` |

## 🔒 DNS, Attribution & Canonical Docs

| Layer | State |
| --- | --- |
| Edge & DNS | `zsh` Free Cloudflare zone, `www` `308 ->` apex, RUM off (`#294`), DNSSEC `active`, Null MX/SPF/DMARC/DKIM live (`#299`) |
| Attribution | `Built jointly by Colorado Startups and Colorado Compute.` (`Support.astro`, JSON-LD) |
| Canonical Docs | [`README.md`](https://github.com/Colorado-Startups/space-peak#readme) · [`MASTER_PLAN.md`](https://github.com/Colorado-Startups/space-peak/blob/main/00_project_system/MASTER_PLAN.md) · [`claims_register.md`](https://github.com/Colorado-Startups/space-peak/blob/main/02_substance/claims_register.md) · [`docs/RUNNING-CHECKS.md`](https://github.com/Colorado-Startups/space-peak/blob/main/docs/RUNNING-CHECKS.md) |
