# Showcase Documentation Cleanup Plan

**Goal:** Every repo in the `shuv1337` profile showcase has a production-ready README with screenshots, GIFs, or diagrams where appropriate.

**Approved decisions (from interactive form):**
- Profile README: **full redesign** with grouped 18-repo structure
- Scope: **18 repos + shuvlr** (19 total)
- `shuvagent`: **make public**, expand README
- `kieran-imagination`: **make public**, full rewrite + screenshot
- Long READMEs (`shuvoice`, `oc-web`): **trim both**, move sections to `docs/`, link from README
- Diagrams: **SVG via `<img>` tag** (`assets/architecture.svg` committed, embedded with `<img>`)
- GIFs: **shuvcrawl**, **sess**, **llm-rust**
- URL strategy: **Phase 0 pre-flight** — verify all URLs before any implementation

---

## Inventory (Verified)

All repos live at `~/repos/<repo>` locally. GitHub org mappings confirmed via `git remote -v`.

| # | Project | GitHub Repo | Local Path | README Size | Status | Task |
|---|---------|-------------|------------|-------------|--------|------|
| 1 | shuvoice | shuv1337/shuvoice | `~/repos/shuvoice` | **26.7K** | Solid, long | **Trim:** move sections to `docs/`, link from README. Verify image links. |
| 2 | shuvgeist | shuv1337/shuvgeist | `~/repos/shuvgeist` | **11.0K** | Has `hero.png` | Verify branding consistency, image links. |
| 3 | shuvcrawl | shuv1337/shuvcrawl | `~/repos/shuvcrawl` | **8.8K** | Strong text | Add screenshot/diagram. **GIF:** CLI crawl progression. |
| 4 | shuvscode | shuv1337/shuvscode | `~/repos/shuvscode` | **12.4K** | Branding assets | Verify build docs, image links. |
| 5 | shuvagent | shuv1337/shuvagent | `~/repos/shuvagent` | **1.2K** | Minimal, currently private | **Make public.** Full rewrite + screenshot. |
| 6 | lazyadmin | shuv1337/lazyadmin | `~/repos/lazyadmin` | **3.7K** | Decent | Add TUI screenshot. |
| 7 | Latitudes Meridian | shuv1337/ltc-knowledge | `~/repos/ltc-knowledge` | **21.2K** | Strong | Screenshot `demo.latitudes.dev`. |
| 8 | Latitudes Gateway | Latitudes-Dev/latitudes-gateway | `~/repos/latitudes-gateway` | **4.3K** | Lean | Add architecture diagram. |
| 9 | Latitudes Tools | Latitudes-Dev/ltc-tools | `~/repos/ltc-tools` | **5.4K** | Moderate | Dashboard screenshot. |
| 10 | Latitudes Go | Latitudes-Dev/ltc-trips-v2 | `~/repos/ltc-trips-v2` | **5.9K** | Moderate | Screenshot trip planning UI. |
| 11 | hermes-dashboard | shuv1337/hermes-dashboard | `~/repos/hermes-dashboard` | **5.5K** | Moderate | Verify `docs/screenshots/` refs, image links. |
| 12 | llm-rust | shuv1337/llm-rust | `~/repos/llm-rust` | **4.2K** | Text-only | Add architecture diagram. **GIF:** interactive prompt flow. |
| 13 | oc-web | shuv1337/oc-web | `~/repos/oc-web` | **21.6K** | Substantial | **Trim:** move sections to `docs/`, link from README. Verify `docs/screenshots/` refs. |
| 14 | tuidoscope | shuv1337/tuidoscope | `~/repos/tuidoscope` | **5.8K** | Has inline images | Verify images committed, render on GitHub. |
| 15 | kieran-imagination | shuv1337/kieran-imagination | `~/repos/kieran-imagination` | **709B** | Boilerplate | **Make public.** Full rewrite + screenshot `kieran.app`. |
| 16 | shuvascii | shuv1337/shuvascii | `~/repos/shuvascii` | **1.1K** | Thin | Expand with feature list, demo screenshot, usage. |
| 17 | sess | shuv1337/sess | `~/repos/sess` | **3.5K** | Decent | TUI screenshot. **GIF:** session search workflow. |
| 18 | openralph | shuv1337/openralph | `~/repos/openralph` | **14.9K** | Has 3 screenshots | Verify all image refs load. |
| 19 | shuvlr | shuv1337/shuvlr | `~/repos/shuvlr` | — | Featured in current profile | Assess README status and add to cleanup. |

---

## Phase 0: URL Pre-Flight (New)

**Before any implementation**, verify all live URLs are reachable.

| Repo | URL | Pre-flight command |
|------|-----|--------------------|
| ltc-knowledge | `demo.latitudes.dev` | `curl -sI "https://demo.latitudes.dev"` |
| latitudes-gateway | governance dashboard (if exists) | **[VERIFY URL]** |
| ltc-tools | ops dashboard | **[VERIFY URL]** |
| ltc-trips-v2 | trip planning UI | **[VERIFY URL]** |
| kieran-imagination | `kieran.app` | `curl -sI "https://kieran.app"` |
| shuvcrawl | API/docs page (if hosted) | **[VERIFY URL]** |

**Gate:** If any URL returns non-2xx or requires auth, flag for decision. Only reachable URLs proceed to Phase 4 screenshot work.

```bash
# Pre-flight script pattern
for url in "https://demo.latitudes.dev" "https://kieran.app"; do
  code=$(curl -sI -o /dev/null -w "%{http_code}" "$url")
  echo "$url -> HTTP $code"
done
```

---

## Phase 1: Visibility Changes (New)

**Prerequisite for repos that need public visibility before profile linking.**

1. **shuvagent** — Make public on GitHub
   ```bash
   gh repo edit shuv1337/shuvagent --visibility public
   ```
2. **kieran-imagination** — Make public on GitHub
   ```bash
   gh repo edit shuv1337/kieran-imagination --visibility public
   ```

**Gate:** Confirm visibility with `gh repo view <repo> --json isPrivate` before proceeding to README work.

---

## Phase 2: Verify Existing Image Links

**Skill:** `dogfood` (browser_navigate + screenshot verification)

Repos with existing screenshots/assets:

1. **shuvoice** — Check `docs/screenshots/` or inline image refs. Capture rendered GitHub README to confirm all images load.
2. **shuvgeist** — Verify `hero.png` renders on GitHub.
3. **shuvscode** — Verify branding asset references.
4. **hermes-dashboard** — Check `docs/screenshots/` directory and refs in README.
5. **oc-web** — Verify `docs/screenshots/` refs render correctly.
6. **tuidoscope** — Verify inline images (`shell.png`, `btop.png`, etc.) committed and render.
7. **openralph** — Verify 3 existing screenshots still load.

```bash
# Image link pre-check (local)
ls ~/repos/<repo>/docs/screenshots/ 2>/dev/null || echo "No docs/screenshots/"
ls ~/repos/<repo>/assets/ 2>/dev/null || echo "No assets/"
grep -oE '\!\[.*?\]\(.*?\)' ~/repos/<repo>/README.md

# GitHub-rendered verification
shuvgeist navigate "https://github.com/shuv1337/<repo>" --new-tab --json
shuvgeist screenshot --tab-id "$TAB_ID" --out /tmp/<repo>-readme.png --max-width 1600
```

---

## Phase 3: Quick Win README Rewrites

**Skill:** direct editing

1. **kieran-imagination** — Full rewrite from 709B boilerplate. Include live link `kieran.app` and screenshot. (Depends on Phase 1 public visibility.)
2. **shuvascii** — Expand 1.1K with feature list, demo screenshot, usage examples.
3. **shuvagent** — Expand 1.2K minimal README into a proper project description. (Depends on Phase 1 public visibility.)
4. **ltc-trips-v2** — Assess whether screenshot is needed; polish if necessary.

---

## Phase 4: Trim Long READMEs

**Repos:** `shuvoice` (26.7K), `oc-web` (21.6K)

**Pattern:**
1. Identify sections to move (installation, API docs, configuration, detailed guides)
2. Create `docs/` directory if it doesn't exist
3. Move sections to `docs/<section>.md`
4. Replace moved content in README with summary + link: `[Full installation guide →](docs/install.md)`
5. Keep in README: hero image, one-line description, quickstart, screenshot, links to docs

---

## Phase 5: Architecture Diagrams

**Skill:** `architecture-diagram` → output SVG → commit → embed via `<img>`

**Format:** `assets/architecture.svg` committed to repo, embedded with:
```markdown
<img src="assets/architecture.svg" alt="Architecture diagram" width="100%">
```

**Repos:**
1. **llm-rust** — Component diagram: tokenizer → model → inference pipeline.
2. **shuvcrawl** — Crawler architecture: scheduler, fetcher, parser, store.
3. **latitudes-gateway** — Governance/policy flow diagram.

```bash
# Workflow: generate via architecture-diagram skill, save SVG, verify on GitHub
```

---

## Phase 6: Web App Screenshots

**Skill:** `dogfood` → `shuvgeist screenshot`

**Prerequisite:** Phase 0 pre-flight passed.

**Verified apps to capture:**

| Repo | URL | Screenshot target |
|------|-----|-------------------|
| ltc-knowledge | `demo.latitudes.dev` | Landing, search, chat |
| ltc-tools | ops dashboard | Dashboard screenshot |
| ltc-trips-v2 | trip planning UI | Trip planning screenshot |
| kieran-imagination | `kieran.app` | Live site screenshot |
| shuvcrawl | API/docs page (if hosted) | Docs page screenshot |

**Workflow per app:**
```bash
shuvgeist status --json
shuvgeist navigate "<URL>" --new-tab --json
TAB_ID=$(jq -r '.tabId' <<< "$NAV_RESULT")
shuvgeist screenshot --tab-id "$TAB_ID" --out ~/repos/<repo>/assets/screenshot.png --max-width 1600
```

---

## Phase 7: TUI / CLI Demos

**Skill:** `dogfood-tui` (zellij adapter for terminal capture)

**Repos:**
1. **lazyadmin** — TUI screenshot or workflow demo.
2. **sess** — TUI screenshot of session manager. + **GIF:** session search workflow.
3. **tuidoscope** — Verify existing inline screenshots sufficient; capture additional if needed.
4. **llm-rust** — CLI demo screenshot. + **GIF:** interactive prompt → response flow.

**Prerequisites per repo (document before capture):**
- Build requirements (`cargo build`, `npm install`, etc.)
- Environment variables or config files
- Whether TUI runs standalone or needs server/database

**Workflow:**
```bash
source ~/repos/shuvbot-skills/dogfood-tui/scripts/adapters/zellij.sh
SESSION="dogfood-<app>-$(date +%Y%m%d)"
adapter_start "$SESSION"
adapter_send "$SESSION" 0 "cd ~/repos/<app> && <run_command>"
adapter_send_key "$SESSION" 0 enter
adapter_wait_for "$SESSION" 0 "<ready_pattern>" 15
adapter_capture_bundle "$SESSION" 0 "~/repos/<repo>/assets/tui-demo"
adapter_cleanup "$SESSION"
```

---

## Phase 8: GIF Demos

**Repos:** shuvcrawl, sess, llm-rust

**Tool:** OS-level `ffmpeg` or `wf-recorder` (dogfood-tui has no native video)

**Workflow:**
1. Set up terminal/zellij with app running
2. Run screen recorder: `wf-recorder -f <repo>/assets/demo.gif`
3. Perform the demo workflow (crawl, search, prompt)
4. Stop recording, optimize GIF

---

## Phase 9: Profile README Redesign

**Target:** `~/repos/shuv1337-profile/README.md` — **Full replacement.**

**Structure:**

```markdown
<!-- Profile README -->

## Latitudes Platform
- ltc-knowledge (Meridian)
- latitudes-gateway (Gateway)
- ltc-tools (Tools)
- ltc-trips-v2 (Go)

## Developer Tools
- shuvgeist
- shuvcrawl
- shuvscode
- shuvoice
- shuvascii
- sess
- llm-rust
- tuidoscope
- lazyadmin
- openralph
- shuvlr

## Experiments
- shuvagent (WIP)
- kieran-imagination
- oc-web
```

**Each project card:**
- Name linking to repo
- One-line description
- Tech tags (badges)
- Screenshot thumbnail (if available) linking to repo

**Note:** The current profile README features `shuvlr`, `openclawssy`, `shitter`, `shuvbot-skills`. Only `shuvlr` was selected for inclusion in this cleanup. The other three (`openclawssy`, `shitter`, `shuvbot-skills`) are **not included** in the redesign scope per the user's decision. If they should appear in the profile README, they will be listed as-is without README cleanup.

---

## Phase 10: Validation Gate

**After all repo changes are committed:**

1. **Image link validation** — For every repo with new assets, open GitHub-rendered README, confirm images load.
2. **Profile README validation** — Screenshot rendered profile page. Check layout, links, mobile rendering.
3. **Cross-link check** — Verify no 404s from profile README to repo links.

```bash
# Validation per repo
shuvgeist navigate "https://github.com/shuv1337/<repo>" --new-tab --json
shuvgeist screenshot --tab-id "$TAB_ID" --out /tmp/validate-<repo>.png --max-width 1600
```

---

## Execution Order

```
Phase 0  (URL pre-flight)     ──► Gate: only reachable URLs proceed
Phase 1  (visibility changes)   ──► Gate: confirm public before README work
         │
         ▼
Phases 2–9  (parallelizable)   ──► Verify links, rewrites, trim, diagrams,
                                   screenshots, TUI, GIFs, profile redesign
         │
         ▼
Phase 10 (validation gate)     ──► Final check before declaring done
```

**Parallel groups within Phases 2–9:**
- Phase 2 + Phase 3 + Phase 4 (text work, no dependencies)
- Phase 5 (diagrams, no dependencies)
- Phase 6 (web screenshots, depends on Phase 0)
- Phase 7 (TUI captures, no dependencies)
- Phase 8 (GIFs, depends on Phase 7 setup)
- Phase 9 (profile README, depends on assets committed)

---

## Open Items (Still Need Resolution During Implementation)

- [ ] **shuvlr README size/status** — Not yet inventoried. Assess during Phase 2.
- [ ] **Latitudes dashboard URLs** — `latitudes-gateway`, `ltc-tools`, `ltc-trips-v2` live URLs unknown. Resolve during Phase 0.
- [ ] **shuvcrawl hosted docs URL** — Unknown if API/docs page is hosted. Resolve during Phase 0.
- [ ] **TUI prerequisites** — Build/run steps for `lazyadmin`, `sess`, `tuidoscope`, `llm-rust` need documentation before Phase 7.

---

## Notes

- All screenshots/diagrams/GIFs must be committed to their respective repos, not referenced externally.
- Use `dogfood` report template for QA findings during screenshot capture.
- Use `dogfood-tui` bundle pattern: `.txt`, `.ansi`, `.png` per capture.
- **Path convention:** All local repo references use `~/repos/<repo>`.
- **README sizes verified:** All sizes from actual `stat -c%s` on local files.
