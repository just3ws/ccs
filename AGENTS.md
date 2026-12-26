# AGENTS.md - Working Context for `just3ws/ccs`

`just3ws/ccs` is the Chicago Code Camp (Rails 3 / Ruby 1.9.3 era) application repository, preserved alongside `../ccs-2025-12` (Docker runtime oracle) and `../ccs-2012-static` (static mirror).

## Start With Verified PVL Artifacts (Avoid Double Work)

Before re-scanning controllers, routes, or logs from scratch, read the verified Panoramic View baseline committed in this repo:
1. [docs/observability/panoramic-sensemaking-report.md](docs/observability/panoramic-sensemaking-report.md) - POSIWID findings, Graphify/Groma blind spots, `http_500` HAML crashes, broken seams with exact file/line anchors, and environment blockers.
2. [docs/observability/panoramic.catalog.v1.json](docs/observability/panoramic.catalog.v1.json) - `panoramic.catalog.v1` contract (`41` verified anchors across `3` domains and `13` assets).
3. [docs/observability/oracle-2025-12-baseline.events.jsonl](docs/observability/oracle-2025-12-baseline.events.jsonl) - `212` `panoramic.event.v1` events projected from the `63` requests in `../ccs-2025-12/log/development.log`.
4. [docs/diagrams/svg/ccs-recovery-map.svg](docs/diagrams/svg/ccs-recovery-map.svg) - Compiled recovery & broken-seam architecture map.

## Non-Negotiable Repository Guardrails

- **Sole Authorship:** Mike Hall `<mike@just3ws.com>` (`just3ws`) is the sole author. Never add AI co-author trailers, badges, or session links.
- **Lineage Boundaries:** Never rewrite historical branches (`prod-2012-05` / `1b5f639`, `archive/master-2018`, `origin/2025-12`). See [.agents/skills/ccs-archival-steward/SKILL.md](.agents/skills/ccs-archival-steward/SKILL.md).
- **Dynamic Extraction Rule:** Do not trust AST-only graphs for `config/routes.rb`, `app/admin/*.rb`, `app/views/*.haml`, or `features/*.feature`; always verify catalog and diff parity with:
  ```bash
  panoramic verify catalog -file docs/observability/panoramic.catalog.v1.json -root .
  panoramic diff -catalog docs/observability/panoramic.catalog.v1.json -events docs/observability/oracle-2025-12-baseline.events.jsonl
  ```
