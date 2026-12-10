# 🚀 Space Peak Wiki

```mermaid
flowchart LR
  DATA["data/ and 02_substance/<br/>claims register"] --> ASTRO["Astro 7 static build<br/>site/"]
  ASTRO --> WB["Cloudflare Workers Builds"]
  WB --> SP["spacepeak.co"]
  SP --> NET["6-region Colorado Startups network"]
  classDef source fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  classDef build fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef live fill:#ECFDF5,stroke:#059669,color:#065F46
  class DATA source
  class ASTRO,WB build
  class SP,NET live
```

## 📊 KPIs

| Fact | State |
| --- | --- |
| Live site | `https://spacepeak.co`, live since 2026-11-28 |
| Geography | Colorado Springs and Fountain |
| Venture thesis | Satellite Sling speculative thesis |
| Builders | Colorado Startups and Colorado Compute |

## 🧭 Architecture and Anchors

| Layer | State |
| --- | --- |
| Facts | `data/` plus `02_substance/` claims register |
| Build | Astro 7 static site in `site/` |
| Deploy | Cloudflare Workers Builds |

## 🔒 DNS and Security Posture

| Control | State |
| --- | --- |
| Redirect and edge | `www` 308, RUM off per `#294` |
| DNSSEC | `active` |
| Null DKIM | `*._domainkey` live via `#299` |
| Registrar | `email_verified: true` |

## 📚 Key Docs

| Document | Purpose |
| --- | --- |
| `docs/START-HERE.md` | Entry point |
| `docs/DATA.md` | Data rules |
| `docs/CHECKS.md` | Checks |
| `docs/RULES.md` | Rules |
| `docs/RUNNING-CHECKS.md` | Running checks |
| `docs/QUALITY.md` | Quality |
| `02_substance/claims_register.md` | Claims register |

## 🎯 Priority-Ordered Issues and Project Board

| Priority | Item | State |
| --- | --- | --- |
| `Next/P1` | `#298` | Sync retired region CSS tokens in `site/src/styles/tokens.css:98-103` after Brand releases updated `dist/tokens.css` |
| `Done/P2` | `#299` | Null DKIM `*._domainkey` live |
| Project | `#11` | https://github.com/orgs/Colorado-Startups/projects/11 |

## 🔗 Quick Links

| Destination | Link |
| --- | --- |
| Repository | https://github.com/Colorado-Startups/space-peak |
| Live site | https://spacepeak.co |
