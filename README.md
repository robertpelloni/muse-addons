# muse-addons

The single registry of everything **Muse**-related that gets built or
installed for Robert Pelloni: addons, helper tools, userscripts, CLI
tools, MCP servers, and scheduled guards — what each one is, where its
canonical home is, and where it is installed.

## The standing rule this repo serves

Robert's rule (Dec 17, 2026): **always install CLI tools, other tools
that would be helpful, MCP servers, etc. — anything that makes Muse
more efficient, effective, or useful — and report what and where in the
main chat.** This repo is the durable ledger behind that rule: every
future install or Muse addition gets an entry here when it lands, so
the inventory never depends on anyone's memory of a chat.

## Layout

| Path | What it is |
|---|---|
| `README.md` | This file — the registry's purpose and the rule it serves. |
| `INSTALLED.md` | The installed-tools inventory: name, purpose, machine + path, version, date, and exact status (installed / staged). |
| `addons/env-helper/` | The Bitwarden env-injector (registry copy). **Canonical home is `robertpelloni/muse-config`** — if the copies ever diverge, muse-config wins and this copy is refreshed from it. See its `ADDON.md`. |
| `addons/userscript/` | Registry entry (pointer only, no code copy) for the muse-no-scroll-jump userscript. Canonical home: `robertpelloni/muse-userscript` (public). See its `ADDON.md`. |
| `.gitignore` | Aggressive secret/runtime/OS exclusions, same hygiene as muse-config. |

## The one rule (same as muse-config)

**Secret VALUES never live in this repo.** Not in files, not in git
history, not in commit messages. Addons are registered by name,
location, and behavior; credential values live only in Bitwarden or a
Muse Secure Vault connection. If a value ever lands here by accident:
rotate it first, then scrub — a value that touched a file is treated as
exposed.

## How entries get added

1. A tool/addon is built or installed and verified (or staged, and
   marked staged — never upgraded on paper).
2. Its `addons/<name>/ADDON.md` (and code copy, when this repo is the
   right home for one) plus a row in `INSTALLED.md` land in the same
   commit.
3. The install is reported in the main chat with what it is and where
   it went, per the standing rule.
