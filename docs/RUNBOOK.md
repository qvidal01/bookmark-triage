---
runbook: true
repo: bookmark-triage
status: paused
type: tool
updated: 2026-12-01
health: unknown
deploy: not deployed
next: confirm the HTML imports landed, then classify the review queue from the 2026-07-26 handoff
owner: personal
verdict: archive
---

# bookmark-triage — Runbook

## Purpose

Sort years of Chrome or Firefox bookmark exports from multiple profiles into clean, importable sets. The CLI deduplicates URLs, probes whether each link still answers, buckets the keepers with `rules.json`, and writes one Netscape HTML file per bucket plus a short queue of links only a person can place. It is for the "two Chrome profiles, hundreds of bookmarks" problem. The same rules can split any two concerns (business and personal, project A and project B).

## Stack

- Python 3 standard library only (`scripts/triage.py`). No third-party packages. README targets macOS and Linux.
- Stages: `parse`, `check`, `classify`, `build`. Each one reads and writes `out/inventory.json` (the inventory of record).
- `rules.json` buckets, first match wins: `followup`, `business`, `homelab`, `personal`. Anything left uses `"default": "review"`. Match order is an exact folder-path segment, then a domain suffix, then a keyword in folder plus title. The checked-in file sets folders and domains only.
- `.gitignore` excludes `data/` (raw HTML exports) and `out/` (generated results). Bookmark URLs can carry tokens or session parameters.

## Where it runs

Local CLI. README and `docs/NEXT_SESSION.md` name no deploy target and no service host. The 2026-07-26 handoff says raw exports exist only on qmac, and that any other machine needs fresh HTML exports before data work. This checkout has neither `data/` nor `out/`. Whether those exports are still on qmac is unknown.

## Run / deploy

Export bookmarks into `data/` (Chrome: Bookmark Manager → ⋮ → Export bookmarks). README says to use HTML exports, because a Chrome profile that syncs from Google can keep an empty local bookmark file until it has synced on this machine.

```bash
python3 scripts/triage.py parse data/*.html
python3 scripts/triage.py check
python3 scripts/triage.py classify
python3 scripts/triage.py build
```

`check` skips URLs that already have a status. README estimates about 2 minutes for about 500 URLs. To probe every URL again:

```bash
python3 scripts/triage.py check --all
```

After editing `rules.json` (re-runs are idempotent):

```bash
python3 scripts/triage.py classify
python3 scripts/triage.py build
```

Import each `out/import_<bucket>.html` through Bookmark Manager → Import. Folder paths are preserved. Leave `data/`, `out/`, and `inventory.json` uncommitted.

## Health & recovery

The repo defines no service and no health check, so health is unknown. Recovery is a re-run of the pipeline. The liveness probe sends no credentials and turns certificate verification off. HTTP 401, 403, 405, and 429 are `auth` (reachable, bot-gated) and stay in the import files. Statuses `dead`, `timeout`, and `error` are omitted from those imports and listed in `out/dead.md`. A public-host timeout gets a curl second opinion and is kept when both clients stall. A private-IP timeout stays unreachable. Read `out/dead.md` before deleting anything. `out/review.md` is the undecided checklist. `out/report.md` is the counts summary.

## Current status

Last commit is `0550b44` (2026-09-02): add an MIT license, and drop the word "private" from the GitHub lines in `docs/NEXT_SESSION.md` and the previous runbook. Local `master` matches `origin/master`. The work tree is clean. The pipeline itself last changed on 2026-07-26: `d76e7cc` (parse, dedupe, liveness, classify, build), `e40e414` (folder and domain rules still present in `rules.json`), and `69b54de` (curl second opinion). `f551568` refreshed the handoff the same day. `03c30bb` (2026-07-29) added the fleet runbook this file replaces.

The 2026-07-26 handoff records one completed run: 1,094 bookmarks folded to 762 unique URLs (alive 638, gated 90, dead plus stale 34) and live buckets business 197, homelab 195, personal 158, followup 119, review 59. `out/` is absent here, so those counts are unverified. The handoff's open user steps are still the next work: confirm the `out/import_*.html` files were imported and the old duplicated folders removed, then walk the review queue and encode each verdict in `rules.json` until that bucket is empty. README roadmap items after that (Bitwarden vault cross-check, an Ollama suggestion pass, a web wrapper) have no code in this repo.

Verdict reason: no code change since 2026-07-26 and no commit since 2026-09-02, so it is dormant, and the stdlib pipeline plus `rules.json` are worth keeping.

## Links

- Git remote: `git@github.com:qvidal01/bookmark-triage.git` (`qvidal01/bookmark-triage`). Public vs private is unknown; the 2026-09-02 commit removed the word private.
- Handoff: `docs/NEXT_SESSION.md` (as of 2026-07-26). It records that no Odoo project exists for this repo. CLAUDE.md names none.
- License: `LICENSE` (MIT, Copyright 2026 Quinn Vidal).
- Config and entry point: `rules.json`, `scripts/triage.py`.
