# ADDON — muse-no-scroll-jump userscript (registry entry)

A Tampermonkey userscript for the Muse web UI: scroll-jump pinning,
the toolbox (marks, presets, sessions checklist + broadcast, draft
autosave, bookmarks, unread divider, search, scroll memory,
export/import), the auto-approve module, and save-point visualization
(anchor highlight + scrollbar rail).

## Registry pointer — no code copy lives here

- **Canonical home:** `robertpelloni/muse-userscript` (**public** GitHub
  repo). This muse-addons entry is a pointer only; the code lives and is
  versioned there.
- **Current version:** v3.5, commit `3c736716` (2026-12-17) —
  save-point visualization (pin anchor highlight + clickable scrollbar
  tick), on top of v3.4's auto-approve module and choice-selector pin
  fix, v3.3's manual-send jump fix, and v3.2's toolbox.
- **Local working copy:** `~/workspace/userscript-v3/muse-no-scroll-jump.user.js`
  on the Muse VM.

## Vendored submodule

- `vendor/muse-auto-approve` in the canonical repo =
  `homieyangg/muse-auto-approve` pinned at `41a1469b` (Release 1.6.0).
- It is a **behavior reference only**: the v3.4 auto-approve module was
  modeled on its behavior; no code was copied.
- **Guard:** the daily cron `muse-auto-approve-submodule-sync` (Muse VM)
  watches the vendored pointer and reports to main chat only when the
  pointer changes or the sync fails.

## Standing caveat

None of the userscript's DOM behavior is live-testable from the VM.
Robert's first live session with each version is the real acceptance
test; failure reports (exact button labels, portal-rendering quirks) go
to main chat and drive the next version.
