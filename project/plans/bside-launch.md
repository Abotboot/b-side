# B-Side launch (JP-BSIDE-LAUNCH)

status: completed
commits: authorized

Objective: B-Side ready for its public launch (Volo's first post on X): no known bugs, everything
Orca expects of a plugin, light, the owner's look, a showcase README, released, listed in the
catalog, installed and opening in the owner's Orca, and Volo's material in
the Volo folder the coordinator named (outside the repository).
Authority: branches, PRs, independent review by another agent family, merge, tag, release and
update of the owner's installed plugin with CI green; computer use on Orca and AIMP (AIMP muted,
left as found). A3 (engine, licence, removing features, exposing the owner's data, Microsoft app
registration, anything that costs money) goes to the coordinator with `ask`.

Scope extension from the owner (coordinator, 2026-11-28), same authority:

- **Phase 1 (blocks the announcement):** a DJ any Orca agent can drive (state, play, pause, next,
  previous, volume, search and play an artist, album or track, queue), tested with a real agent;
  open source (CONTRIBUTING, issue templates, 3 to 5 real good first issues, one-line invitation);
  README and Volo material positioned as "your own music, local or in the cloud, inside Orca, with a
  DJ any agent can drive"; flags in the README language bar.
- **Phase 2 (after the announcement):** Dropbox and Google Drive with the OneDrive pattern (own app,
  PKCE without secret, read only, token in `secrets:own`, `src/cloud/` reused). Dropbox: the owner has
  no account; he creates a free one with demo albums, or a test account. Google Drive: test mode
  (sign-in expires every 7 days: document it, and the panel shows a reconnect notice). Google
  verification: research the current requirements (consent screen, privacy policy, home page,
  verified domain, CASA for restricted scopes such as drive.readonly, and its cost); first check
  with real evidence whether `drive.file` plus Google Picker (from Orca's panel) gives read access to
  a chosen music folder and its subfolders, which would avoid the restricted scope. Anything that
  costs money or needs the owner (domain, account, forms, app registrations) goes to the coordinator
  with `ask`, with cost and time; nothing is paid without his OK.

Routing (requested = effective unless noted): this Worker Claude Code `claude-sonnet-5-5`.
DJ live tests: Codex structured workers, requested agent codex with no model (effective
`gpt-6.2-sol`, effort high, Orca's default). Independent review: Codex (other family), see below.
Quota at start (2026-11-28): Claude 5 h 9 %, week 15 %; Codex 5 h 0 %, week 36 %.

## Audit (2026-11-28, ordered by impact)

| Finding | Impact | State |
|---|---|---|
| Every OneDrive play opened its `.m3u8` as a new AIMP playlist tab (`B-Side-Cloud-{time}`) | high | fixed (acc3537) |
| Cloud "Previous" could not go back past the chosen track | high | fixed (acc3537) |
| Cloud lists over about an hour stopped: links expire and AIMP skips a failed link in under a second (measured with a 403 server) | high | fixed: 40-minute chunks, renewed (acc3537) |
| Panel redrew the progress bar every frame: 9.4 % of a core with AIMP stopped | high | fixed: 0.4 % (8d5fa6c) |
| Panel stopped asking when hidden, so the worker was reaped and a cloud queue got no more links | medium | fixed: slow poll while a cloud track plays; status bar keeps the worker up (8d5fa6c, 59c799d) |
| The owner's test collection showed twice (library folder = synced copy of the connected OneDrive folder) | medium | fixed: one copy per album folder (acc3537) |
| 240 px sidebar: transport row overflowed (repeat cut, sideways scroll) | medium | fixed (8d5fa6c) |
| CD skin tinted every surface with the cover (owner: "normal mode, all dark black") | medium | fixed: deep black, cover as a hint (8d5fa6c) |
| Connect OneDrive page: sign-in code unstyled, buttons left-aligned, not per skin | medium | fixed (8d5fa6c) |
| No way for agents to drive the music | high (owner's phase 1) | added: DJ (59c799d, 03e6f51) |
| Orca 1.4.280 keeps `contributes.mcpServers` off ("until the feature ships", `ORCA_MCP_SERVERS=1`): a Codex agent saw no b-side tools | high | worked around: `/dj/{tool}` route + opt-in agent skill; MCP stays declared |
| Owner's Orca runs 2.4.0 while the catalog lists 2.4.2 | medium | update at release |
| AIMP keeps test tabs (cloud3, mc, My Clouds (2), 5 x B-Side-Cloud) | low | clean at the end |
| Two installs share `%LOCALAPPDATA%\B-Side` caches (dev and catalog) | low | issue #33 |
| Lyrics A−/A+ covers the last line at 240 px; Cassette splits the OneDrive link label at 240 px | low | issues #30, #32 |
| Accessibility: every button named (static check + i18n labels), `:focus-visible` rings, AA contrast from the palette, keyboard (Space, arrows, Escape) | ok | verified |
| Edge cases (review sheets x3 skins, light and dark, 240/400/1100 px): AIMP closed, no music, folder missing, 10 000+ tracks, scanning, first run, OneDrive states | ok | verified (scratch review sheets) |
| Catalog: `status.json` lists `icaceresc/b-side` at `refs/tags/icaceresc/b-side/2.4.2` | ok | verified |

## Measurements (dev plugin in Orca 1.4.280, AIMP muted, 60 s each, % of one core)

| Process | Before (2.4.2 panel) at rest / playing | After (2.5.0) at rest / playing | Memory after (working set / private) |
|---|---|---|---|
| Worker (Orca plugin host) | 0.08 % / 0.03 % | 0.10 % / 0.03 % | 173 MB / 65 MB |
| Native helper | 0.03 % / 0.08 % | 0.05 % / 0.00 % | 8 MB / 1.5 MB |
| Panel (renderer) | 9.43 % / 14.69 % | 0.42 % / 1.43 % | 184-189 MB / 40-45 MB |

## Steps

Phase 1

- [x] Audit baseline (table above).
- [x] Cloud playback without new tabs, Previous, long lists; tests; live on AIMP with a local HTTP
      server standing in for OneDrive (acc3537).
- [x] One copy of a collection that is both a library folder and a connected OneDrive folder (acc3537).
- [x] Performance, 240 px, CD black, OneDrive page, accessibility and edge cases (8d5fa6c).
- [x] DJ for agents: MCP declared, `/dj/{tool}`, agent skill, status bar, palette commands; tests;
      live with a Codex agent through the skill (album, list, queue, next, volume 0, pause).
- [x] Images regenerated (store, README, hero), README x6 with flags, guide x6, CHANGELOG,
      CONTRIBUTING, issue templates, good first issues #30-#33.
- [x] Volo material: 3 skins in Orca, 26 s demo MP4 with original audio, frases.md.
- [x] Independent review rounds 1-6 (Codex `gpt-6.2-sol` high, read only, task_24698f8c4856 and
      follow-ups): 2 blocking and 9 important findings fixed in 6003231, ddff033, 0d8ecac, 215d656,
      35d3b11, 8d6dc13; CI green on each; 240 tests pass.
- [x] Review rounds 7-10 (same Codex reviewer, read only): 6 important findings fixed in 3d18466,
      36564d9, a3fc8ee; the reviewer's last answer on a3fc8ee: no blocking or important finding open.
      241 tests pass; live regression on AIMP (also starting from AIMP closed: 4.3 s, muted).
- [x] PR #34 merged as abf90b0 (CI green); annotated tag `v2.5.0`, tag CI run 46210939058 green
      (pins ok); release https://github.com/icaceresc/b-side/releases/tag/v2.5.0 with
      `bside-helper-x64.exe`, `bside-helper-arm64.exe`, `SHA256SUMS` from that run (`sha256sum -c` OK,
      `native/pins.mjs` ok). Catalog: `status.json` `icaceresc/b-side` `listed`, ref `v2.5.0`;
      `orca-catalog.json` release 2.5.0, commit abf90b0, contentHash ee3c0399... (equal to the
      owner's install).
- [x] Owner's plugin: `orca plugin update icaceresc.b-side` 2.4.0 -> 2.5.0 (approved), running; native
      helper 2.5.0 downloaded and pinned (log); library 642 tracks; DJ answers at 127.0.0.1:47729 on his
      library. Agent skill on at his request (#61): the plugin wrote ~/.claude/skills/b-side and
      ~/.agents/skills/b-side; a new Claude (haiku) and a new Codex session both list the skill.
- [x] AIMP: unmuted, volume 64 (its value at the start), verified through the DJ; the owner now plays
      his music in it. Dev plugin `local.b-side` unloaded and its settings and storage put back; the
      dev-written skill files removed before the owner's install wrote its own; the shared helper
      backoff left by the dev copy (a 404 before the release existed) cleared (kept in scratch).
- [x] Reported to the coordinator: the owner's AIMP was unmuted for under a second once (setting the
      volume through the Remote API unmutes AIMP) while taking the Volo shots.

Pending outside this mission's DONE: the owner's AIMP still has the old test playlist tabs
(cloud3, mc, My Clouds (2), five B-Side-Cloud-{time}); closing them needs AIMP's window or AIMP
closed, and the owner is listening, so they wait for him (or a later pass with his OK). Phase 2
(Dropbox and Google Drive) continues in project/plans/bside-clouds.md.

Phase 2 (after the announcement)

- [x] Moved to its own plan: project/plans/bside-clouds.md.
