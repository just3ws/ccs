---
title: "Chicago Code Camp (just3ws/ccs) - Panoramic View Sensemaking Report"
description: "Verified POSIWID baseline, static-vs-runtime catalog, broken seams, environment blockers, and next-agent resumption guide."
status: active
updated: "2026-12-26"
audience: human-and-agent
initiative: "Panoramic View Labs (PVL, pronounced Pavel)"
source_revision: "be490f4"
oracle_revision: "cb5d6d3"
related:
  - docs/observability/panoramic.catalog.v1.json
  - docs/observability/oracle-2025-12-baseline.events.jsonl
  - docs/diagrams/svg/ccs-recovery-map.svg
  - doc/retrospective-and-roadmap.md
---

# Chicago Code Camp (`ccs`) Panoramic View Sensemaking Report

> **Start here before re-scanning `ccs`.** Static recovery, oracle log projection, Draft 2020-12 catalog anchoring, and visual broken-seam mapping are already verified and committed. Pick up from Section 4 instead of rediscovering routes, views, or tooling limits.

---

## 1. POSIWID Empirical Summary ("The Purpose of the System Is What It Does")

Static source inspection (`Graphify` + routes + `.feature` files) produced an initial hypothesis catalog (`11` initial assumptions). Projecting all `63` HTTP requests from the runnable Docker oracle log (`../ccs-2025-12/log/development.log`) into [`oracle-2025-12-baseline.events.jsonl`](oracle-2025-12-baseline.events.jsonl) (`212` `panoramic.event.v1` records) and running `panoramic diff` tested that hypothesis against real execution:

| Metric (`panoramic diff`) | Initial Static Pass | Reconciled Pass | Operational Meaning for Next Agent |
|---|---|---|---|
| **Events processed** | `212` | `212` | `63` HTTP request pairs (`closed_pairs: 63`, `open_wip: 0`) |
| **Matched workflows/gates** | `4` | `8` | Public showcase, schedule, CMS, CFP submit, sponsors, admin, Devise auth, feature flags |
| **Shadow paths** | `4` | `0` | Uncovered live ActiveAdmin, `Feature.ok?`, `/sponsors`, dual Devise scopes |
| **Dead / unexercised branches** | `5` | `5` | `preregistration-interest`, `submission-review-and-promotion`, `speaker-csv-import`, `cancan-role-boundary`, `chicago-code-camp-lifecycle` |
| **Runtime interrupts** | `2` (`http_500`) | `2` (`http_500`) | Real HAML view crashes exposed only during execution |

**Three-Account Reconciliation Rules Established:**
1. Organizers actually administered the conference through `ActiveAdmin` (`AdminUser` separate Devise scope, `10` oracle requests) while `SubmissionsController#accept` / `#reject` stayed broken (`ruby-debug`, `raise TODO`).
2. `Feature.ok?(:image_logo)` and `Feature.ok?(:preregistrations)` executed `86` database lookups across `63` HTTP requests (`43` each), acting as an invisible layout gate.
3. Unmatched URLs hitting `match '/:path' => 'contents#show'` produced `4/4` `302` redirects back to `root_url` rather than serving pages.

---

## 2. Tooling & Codebase Blind Spots Already Paid Down

Do **not** waste time re-discovering these static extraction limits in `ccs`:
1. **`groma init` hangs interactively:** Requires terminal multi-select for `@groma/scanner-*` packages. For cold/legacy recovery, run `graphify update .` + `panoramic catalog-export` (which now includes cold directory fallback in `panoramic-go`) instead of blocking on `groma init`.
2. **Graphify AST ignores Ruby DSLs & HAML/Gherkin (`0.9.129`):**
   - `169 of 411` files (`41%`) were skipped (`app/views/*.haml`, `features/*.feature`, `config/*.yml`). Both `HTTP 500` crashes lived inside `.haml` templates.
   - `72` Ruby files yielded zero AST symbols (`config/routes.rb`, `app/admin/*.rb`). Route ordering, Devise mount scopes, and ActiveAdmin definitions had to be read directly.
3. **Historical specs are commented out:** All four files in `features/*.feature` (`administration`, `authentication`, `contents`, `submissions`) plus specs inside `spec/controllers/submissions_controller_spec.rb` and `spec/mailers/notifications_spec.rb` are commented out. Only `sesja_spec.rb`, `content_spec.rb`, `formatter_spec.rb`, `generator_spec.rb`, and `notifications_controller_spec.rb` carry active unit checks.

---

## 3. Verified Defects & Broken Seams Registry (Source-Anchored)

Every item below is already anchored in [`panoramic.catalog.v1.json`](panoramic.catalog.v1.json) (`41` verified anchors via `panoramic verify catalog`) and drawn in [`ccs-recovery-map.svg`](../diagrams/svg/ccs-recovery-map.svg):

| Asset ID | Defect / Tension | Primary Anchor | Oracle / Code Evidence |
|---|---|---|---|
| `workflow/schedule-publication` | **500 crash on printable view** | [`app/views/schedules/printable.html.haml:1`](../../app/views/schedules/printable.html.haml#L1) | `.flatten!.compact!.uniq!.sort!` crashes (`nil.compact!`) when any bang step returns `nil`. |
| `workflow/talk-submission-and-auto-speaker` | **500 crash on anonymous `/submissions`** | [`app/views/submissions/index.html.haml:4`](../../app/views/submissions/index.html.haml#L4) | Dereferences `current_user.id` outside `if user_signed_in?` guard. |
| `workflow/talk-submission-and-auto-speaker` | **Skipped confirmation + flash password** | [`app/controllers/submissions_controller.rb:84-142`](../../app/controllers/submissions_controller.rb#L84-L142) | Calls `user.skip_confirmation!`, comments out `Devise::Mailer`, flashes raw `temporary_password`. |
| `workflow/submission-review-and-promotion` | **Leftover debugger, unsaved FK, `raise TODO`** | [`app/controllers/submissions_controller.rb:22-65`](../../app/controllers/submissions_controller.rb#L22-L65) | Line 24 runs `require 'ruby-debug'; debugger`; `#accept` creates `Sesja` without calling `submission.save!`; `#reject` runs `raise TODO` (line 61). |
| `gate/feature-flag-switch` | **No-op `before_save :format_name`** | [`app/models/feature.rb:28-32`](../../app/models/feature.rb#L28-L32) | Instance `#format_name` computes string without assigning `self.name = ...`. |
| `workflow/speaker-rsvp-and-public-showcase` | **Empty stub + hardcoded recipient** | [`app/models/user.rb:66`](../../app/models/user.rb#L66), [`app/mailers/notifications.rb:9`](../../app/mailers/notifications.rb#L9) | `User#displayable?` is `# TODO`; `Notifications#speaker_reminder` hardcodes `:to => "mdh@just3ws.com"`. |
| `workflow/speaker-csv-import` | **Dead route/controller/model seam** | [`app/controllers/imports_controller.rb:1-81`](../../app/controllers/imports_controller.rb#L1-L81), [`app/models/import.rb:1-39`](../../app/models/import.rb#L1-L39) | Live routes `/imports` and `/import/proc/:id` point into 100% commented controller + half-disabled Paperclip validation. |

---

## 4. Environment Constraints & Next Execution Slice

### Known Local Machine Constraints (As of `2026-12-26`)
- **Host Ruby (`4.0.10`):** Cannot execute Rails 3.0 / Ruby 1.9.3 `Gemfile.lock` directly; must run inside `../ccs-2025-12` (Ubuntu 14.04 + Ruby 1.9.3 + Postgres 9.6).
- **Colima state:** `zsvc start colima` currently fails with `disk 'colima' already exists (/Users/mike/.colima/_lima/_disks/colima)`. Clear or migrate Colima cleanly with the operator before booting containers; do not wipe the VM disk blindly.
- **Postgres port conflict:** Host `postgresql@18` listens on `:5432` (`my` DB). When starting `../ccs-2025-12`, override its published `db` host port away from `5432` (e.g., `5433:5432`) or drop host port publishing so `ccs_db` stays reachable only on the Compose network.

### Next Concrete Work Package (When Live Container Boots)
1. **Boot & Baseline Specs:** Start `../ccs-2025-12` (`bundle exec rspec` + `bundle exec cucumber`) and record exact pass/fail counts before changing application code.
2. **Lay Initial Trackers (Zero-SDK Ruby 1.9.3 Probe):** Subscribe to `ActiveSupport::Notifications` (`process_action.action_controller`) + Rack error rescue inside `test`/`development`, emitting low-cardinality `panoramic.event.v1` JSONL (or OTLP over `Net::HTTP` to `host.docker.internal:4318`) with:
   - `service.name = "ccs"`, `cohort = "control"` (spec/oracle runs) vs `"operational"`
   - `boundary.role` (`ingress` -> `egress` / `error` / `gate`) carrying `pair_id`, `journey_id`, and `narrative_ref` matching [`panoramic.catalog.v1.json`](panoramic.catalog.v1.json)
3. **Close the 5 Unexercised `dead_branches` in `panoramic diff`:** Drive specs/probes through `POST /preregistrations`, `#accept`/`#reject`, `/imports`, anonymous/admin `CanCan` permission boundaries, and full edition flow, then repair the verified seams in Section 3 under characterization test protection.

---

## 5. Fast Verification Commands (Re-Run Before Editing)

```bash
panoramic audit -root .
panoramic log-project -profile rails -in ../ccs-2025-12/log/development.log \
  -out docs/observability/oracle-2025-12-baseline.events.jsonl \
  -service ccs -namespace chicago-code-camp -env oracle-2025-12 -revision cb5d6d3 \
  -cohort control -journey oracle-session-2026-11-19 -map docs/observability/log-workflow-map.json
panoramic verify catalog -file docs/observability/panoramic.catalog.v1.json -root .
panoramic diff -catalog docs/observability/panoramic.catalog.v1.json -events docs/observability/oracle-2025-12-baseline.events.jsonl -compare control:operational
d2 --layout=elk --theme=200 --pad=24 docs/diagrams/ccs-recovery-map.d2 docs/diagrams/svg/ccs-recovery-map.svg
```
