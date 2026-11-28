# B-Side launch (JP-BSIDE-LAUNCH)

status: active
commits: authorized

Objective: B-Side ready for its public launch (Volo's first post on X): no known bugs, everything
Orca expects of a plugin, light, the owner's look, a showcase README, released, listed in the
catalog, installed and opening in the owner's Orca, and Volo's material in
`C:\Users\isaia\Pictures\Bots\Volo\b-side\`. Authority: branches, PRs, independent review by
another agent family, merge, tag, release and update of the owner's installed plugin with CI green;
computer use on Orca and AIMP (AIMP muted, left as found). A3 (engine, licence, removing features,
exposing the owner's data, Microsoft app registration) goes to the coordinator with `ask`.

Routing (requested = effective unless noted): orchestration and implementation Claude Code
`claude-sonnet-5-5` (effort as dispatched); independent review Codex default model, medium or high
(other family). Quota at start (2026-11-28): Claude 5 h 9 %, week 15 %; Codex 5 h 0 %, week 36 %.

## Audit (2026-11-28, ordered by impact)

| Finding | Impact | State |
|---|---|---|
| Every OneDrive play opened its `.m3u8` as a new AIMP playlist tab (`B-Side-Cloud-<time>`): 5 left in AIMP | high | fixing |
| Cloud "Previous" cannot go back past the chosen track (the list started there) | high | fixing |
| Cloud lists over about an hour stop: Graph download links expire and AIMP skips a failed link in under a second (measured with a 403 server) | high | fixing |
| The Hi-Fi Collection shows twice on LaCreatura: `libraryFolders` is the PC's synced OneDrive folder and the same folder is connected through Graph | medium | fixing |
| Owner's Orca runs 2.4.0 while the catalog lists 2.4.2 | medium | update at release |
| AIMP keeps test tabs (cloud3, mc, My Clouds (2), 5 x B-Side-Cloud) | low | clean at the end |
| Catalog: `status.json` lists `icaceresc/b-side` at `refs/tags/icaceresc/b-side/2.4.2` | ok | verified |
| Repo: tests 226 pass / 7 skipped, `orca plugin validate` and `check` ok, size budget ok, CI v2.4.2 green | ok | verified |

## Steps

- [x] Audit baseline (table above).
- [ ] Cloud playback without new tabs, Previous, long lists (src/playback.mjs), tests.
- [ ] One copy of a collection that is both a library folder and a connected OneDrive folder.
- [ ] Edge cases, accessibility and performance audit; fixes.
- [ ] README showcase x6 with per-skin images (demo content only).
- [ ] Volo material.
- [ ] Independent review (other family), nothing open.
- [ ] PR, CI, merge, tag, release; catalog lists it; owner's plugin updated and opening.
- [ ] AIMP left as found (test tabs closed); repo only `main`; plan completed.
