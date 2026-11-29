# B-Side: Dropbox and Google Drive (phase 2 of JP-BSIDE-LAUNCH)

status: active
commits: authorized

Objective: after the launch (2.5.0), add Dropbox and Google Drive as clouds with the OneDrive
pattern (src/cloud/): B-Side's own app, PKCE without a secret, read only, the sign-in sealed in
`secrets:own`, the chosen folders listed into the library, playback streamed in AIMP. Same
authority as the launch (branches, PRs, review by another agent family, merge, tag, release,
update of the owner's install with CI green). Anything that costs money or needs the owner
(registrations, accounts, domain, forms, approvals) goes to the coordinator with `ask`, with exact
short steps, cost and time; nothing is paid without his OK.

Owner's choices (coordinator, 2026-11-28):

- Dropbox: an app in Dropbox's App Console (PKCE, no secret; `files.content.read` plus the minimum
  metadata scope); the App key is not secret. The owner has no Dropbox account: he creates a free
  one with demo albums, or a test account.
- Google Drive: tested with the owner's Google account in testing mode (the sign-in expires every 7
  days): say so in the README and the guide, and the panel shows a reconnect notice. The owner wants
  Google to verify what is needed.

## Steps

- [ ] Google: research from Google's own sources what verification needs today (OAuth consent
      screen, privacy policy, home page, verified domain; for restricted Drive scopes such as
      `drive.readonly` the yearly security assessment, CASA, and its cost).
- [ ] Google: check with real evidence whether `drive.file` plus Google Picker gives read access to a
      chosen music folder's files and subfolders, and whether Picker works from Orca's panel (not a
      common browser). If it reads a collection, it is the recommended path (no restricted scope).
- [ ] Ask the coordinator for the owner's decisions and actions (app registrations, accounts, any
      cost), with exact short steps.
- [ ] A provider adapter in src/cloud/ (only if cheap), then Dropbox, then Google Drive; tests;
      guide and README x6; independent review; release; owner's install updated.
