# Code Camp Server (`ccs`): Archival Retrospective, Surfaces & Roadmap

## 1. Where "Here" Really Is

This repository (`just3ws/ccs`) is the Rails application that powered **Chicago Code Camp** (`chicagocodecamp.com`) across May 2010, May 2011, and May 2012.

| Surface | Location / Identifier | Current State |
| :--- | :--- | :--- |
| **Production Anchor Tag** | `prod-2012-05` (`1b5f639`, `2012-05-15`) | Tagged & pushed to `origin` |
| **Active Default Branch** | `main` (`627e8c8+`) | Branched from `1b5f639`, relicensed to **GNU AGPL v3** |
| **Archived Branch** | `archive/master-2018` (`2438832`) | Preserves 2018 tweaks; `origin/master` deleted |
| **Historical Branches** | `origin/2012-05`, `origin/2.0`, `origin/2025-12` | Preserved untouched on `origin` |
| **2012 Colima Oracle** | `../ccs-2025-12` (`origin/2025-12`) | Dockerized Ruby `1.9.3-p551` + Postgres 9.6 + Memcached 1.6 (spun down cleanly) |
| **Static HTML Mirror** | `../ccs-2012-static` | Offline `wget` mirror + `chicago-code-camp-2012-walkthrough.mp4` (1080p, 49s) |
| **`just3ws.localhost` Series** | `/ai/series/chicago-code-camp/` | Hub + Episodes 01–03 + 23 screenshots in `assets/images/chicago-code-camp-2012/` |
| **`media-pipeline` & YouTube** | Playlist `PLFRktsUF3P4o` (`chicago-code-camp`) | Target synced; walkthrough MP4 staged in `pending/` |

---

## 2. Git Lineage & Archival Flow

```mermaid
flowchart LR
  A["2010-01-23 First Commit (a8f4b11)"] --> B["2010-04-07 GPL v2"]
  B --> C["2011 Rails 3 Rebuild (489 commits)"]
  C --> D["2012-05-15 Last Prod Commit (1b5f639 / prod-2012-05)"]
  D --> E["2018-07-16 master (2438832 -> archive/master-2018)"]
  E --> F["2025-12 Docker Ruby 1.9.3 Oracle (origin/2025-12)"]
  D --> G["main (627e8c8 GNU AGPL v3)"]
  G --> H["Modern Code Camp Server (Rails 8 + Railway)"]
```

---

## 3. Cross-Repo Surface Map

```mermaid
flowchart TD
  CCS["just3ws/ccs (main @ AGPLv3)"] -->|"prod-2012-05 oracle"| ORACLE["ccs-2025-12 (Colima Docker)"]
  ORACLE -->|"wget mirror + ffmpeg"| STATIC["ccs-2012-static (HTML + 1080p MP4)"]
  ORACLE -->|"Playwright 23 captures"| SITE["just3ws.github.io (/ai/series/chicago-code-camp/)"]
  WAYBACK["Internet Archive (May 2012)"] -->|"1:1 sponsor/speaker/schedule match"| SITE
  STATIC -->|"chicago-code-camp-2012-walkthrough.mp4"| MP["media-pipeline (target: chicago-code-camp)"]
  MP -->|"YoutubeClient"| YT["YouTube Playlist PLFRktsUF3P4o"]
```

---

## 4. Tooling & Documentation Inventory

- **CLI helper:** [`script/ccs-archive`](../script/ccs-archive) (`--help`, `status`, `boot`, `down`, `snapshot`)
- **Manpage:** [`doc/man/ccs-archive.1`](man/ccs-archive.1) (`man ./doc/man/ccs-archive.1`)
- **Agent skill:** [`.agents/skills/ccs-archival-steward/SKILL.md`](../.agents/skills/ccs-archival-steward/SKILL.md)
- **Specialist agent:** [`.agents/agents/ccs-historian.md`](../.agents/agents/ccs-historian.md)

---

## 5. Recommendations: Where to Go Next

1. **Publish the `just3ws.github.io` & `media-pipeline` changes:**
   - Review and commit the new `ai/series/chicago-code-camp/`, `assets/images/chicago-code-camp-2012/`, and `_data/media_intake_targets.yml` changes in `just3ws.github.io`, and `config/youtube_playlist_descriptions.yml` in `media-pipeline`.
   - Complete the mandatory editorial review in `media-pipeline` once `chicago-code-camp-2012-walkthrough.mp4` finishes enrichment.
2. **Level up the video series (optional):**
   - Add lower-third chapter titles and voiceover to `chicago-code-camp-2012-walkthrough.mp4` using `ffmpeg-full`, and record live ActiveAdmin / Rails console segments for Episodes 02 and 03.
3. **Modernize `main` into Code Camp Server (Rails 8 + Railway):**
   - Keep `../ccs-2025-12` as the runnable 2012 behavioral oracle.
   - Generate a fresh Rails 8 skeleton on current Ruby inside `main` (preserving 100% of git history), port the 19-table schema and 17 models, replace `activeadmin`/`formtastic`/`cancan`/`devise ~1`/`heroku_san`, and extract Chicago Code Camp-specific config into event settings.

---

## 6. Recovered Panoramic View Map & Empirical POSIWID Diff

Full sensemaking handoff for resuming agents: [`docs/observability/panoramic-sensemaking-report.md`](../docs/observability/panoramic-sensemaking-report.md). Static Graphify AST extraction and route/DSL inspection formed an initial hypothesis catalog (`docs/observability/panoramic.catalog.v1.json`). Projecting the 63 HTTP requests recorded in `../ccs-2025-12/log/development.log` into [`docs/observability/oracle-2025-12-baseline.events.jsonl`](../docs/observability/oracle-2025-12-baseline.events.jsonl) (`212` `panoramic.event.v1` events) and running `panoramic diff` tested that hypothesis against what the system actually did:

- **Four Live Shadow Paths Discovered (`panoramic diff` before catalog refinement):**
  1. **ActiveAdmin Backoffice (`workflow/admin-backoffice`):** Organizers operated the event via `ActiveAdmin` (`AdminUser` scope, `10` live requests across Dashboard, Features, Sesjas, Submissions, Users, Schedules, and Sponsors) while `SubmissionsController#accept`/`#reject` remained unfinished (`ruby-debug`, `raise TODO`).
  2. **Feature Flag Layout Gate (`gate/feature-flag-switch`):** `Feature.ok?(:image_logo)` and `Feature.ok?(:preregistrations)` fired `43` times each (`86` DB queries across `63` requests). Inspection also exposed a bug in [`app/models/feature.rb`](../app/models/feature.rb): `before_save :format_name` computes the formatted string without assigning `self.name = ...`.
  3. **Public Sponsors Directory (`workflow/public-sponsors-directory`):** `GET /sponsors` (`6` oracle requests) backed by `SponsorshipLevel`, Paperclip S3 logos, and `caches_page`.
  4. **Dual Devise Auth Scope (`workflow/user-authentication`):** Separate `User` routes (`/d/users/*`) vs `AdminUser` routes (`/admin/login`).
- **Two Real `HTTP 500` Crashes Exposed in Unparsed `.haml` Views:**
  - `GET /schedules?printable=true` -> `ActionView::Template::Error (nil.compact!)` at [`app/views/schedules/printable.html.haml:1`](../app/views/schedules/printable.html.haml#L1) due to chained bang array mutators (`flatten!.compact!.uniq!.sort!`).
  - `GET /submissions` (anonymous) -> `ActionView::Template::Error (Called id for nil)` at [`app/views/submissions/index.html.haml:4`](../app/views/submissions/index.html.haml#L4) calling `current_user.id` outside the `user_signed_in?` guard.
- **Unexercised & Commented Spec State:** All 4 behavioral Cucumber specs (`features/*.feature`) and `SubmissionsController` / `Notifications` specs are commented out, leaving `preregistration-interest`, `submission-review-and-promotion`, and `speaker-csv-import` unverified by runtime execution until live container specs run.

Refining `panoramic.catalog.v1.json` and [`docs/diagrams/svg/ccs-recovery-map.svg`](../docs/diagrams/svg/ccs-recovery-map.svg) ([D2 source](../docs/diagrams/ccs-recovery-map.d2)) collapsed `shadow_paths` from `4` to `0` while keeping the `5` unexercised/dead branches explicitly visible for the live test harness.

### Embedded Workflows & Broken Seams Inventory
1. **Preregistration Interest Loop (`workflow/preregistration-interest`):** `POST /preregistrations` stores `NEW` leads and exposes CSV exports; no confirmation mail or controller spec.
2. **CFP Submission & Auto-Speaker Provisioning (`workflow/talk-submission-and-auto-speaker`):** `POST /submissions` auto-provisions `speaker` accounts, skips Devise confirmation, flashes temporary passwords inline (`features/submissions.feature`), and `GET /submissions` crashes 500 for anonymous requests.
3. **Committee Review -> Sesja Promotion (`workflow/submission-review-and-promotion`, Broken Seams):** `#accept` hits leftover `require 'ruby-debug'; debugger` (line 24), fails to call `submission.save!` after assigning `sesja_id`, comments out acceptance mail, and `#reject` runs `raise TODO`.
4. **Speaker RSVP & Showcase (`workflow/speaker-rsvp-and-public-showcase`):** Filters by `Sesja.displayable` and `VERSION_TAG`; `User#displayable?` is an empty stub (`# TODO`) and `Notifications#speaker_reminder` hardcodes `:to => "mdh@just3ws.com"`.
5. **Schedule Matrix Publication (`workflow/schedule-publication`):** Renders `Schedule.assigned` via HTML, `.atom`, and `?printable=true` (500 crash in `printable.html.haml:1` on nil bang-chain).
6. **ActiveAdmin Backoffice (`workflow/admin-backoffice`), Feature Gate (`gate/feature-flag-switch`), Public Sponsors (`workflow/public-sponsors-directory`), & User Devise Auth (`workflow/user-authentication`):** Live runtime backbone surfaced by oracle execution.
7. **CSV Speaker Bulk Import (`workflow/speaker-csv-import`, Dead Seam):** Live routes `/imports` & `/import/proc/:id` point into commented-out `ImportsController` + half-disabled Paperclip `Import`.
8. **CMS Catch-All Pages (`workflow/cms-catchall-content`) & CanCan Gate (`gate/cancan-role-boundary`):** Catch-all `/:path` produced `4/4` `302` redirects in oracle logs.

**Recovery Order Before Rails 8 Rewrite:** Recover Colima / boot `../ccs-2025-12` (mapping Postgres off conflicting host port `5432`) -> lay `ActiveSupport::Notifications` / Rack `panoramic.event.v1` probes + uncomment/run `rspec` & `cucumber` characterization specs -> fix the HAML `500` crashes, strip `ruby-debug`, persist `submission.sesja_id`, implement `#reject`, fix `Feature#format_name` & mailers, retire/rebuild `/imports` -> modernize onto Rails 8 + Railway.
