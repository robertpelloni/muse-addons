# ADDON — env-helper (Bitwarden env injector)

Registry copy of the Bitwarden env-injector: `bw-env.ps1` / `bw-env.sh`
pull credential values from Bitwarden into a live session's environment
at runtime, so no filled `.env` ever sits on a disk. Usage, design, and
honest limits live in the copied `README.md` beside this file.

## Canonical home — read this first

- **Canonical:** `robertpelloni/muse-config`, folder `env-helper/`,
  commit `d7d5a1c9` (2026-12-17).
- **This copy:** a byte-identical registry copy in
  `robertpelloni/muse-addons`, made 2026-12-17 so the addons ledger
  carries the tool itself, not just a mention of it.
- **Divergence rule: muse-config wins.** If the two copies ever differ,
  the muse-config copy is canonical and this copy is refreshed from it —
  never the other way around.

## Files in this copy

| File | What it is |
|---|---|
| `bw-env.ps1` | Windows helper (pink/laptop): injects vault values into the calling session's process environment. Prints names/results only. |
| `bw-env.sh` | Bash twin (this VM): `export` lines to stdout for `eval`, plus a values-free `--check` mode. |
| `names.map` | Env-name → Bitwarden-item-name mapping. Names only, never values. |
| `README.md` | The design, per-machine setup, usage, and honest limits (copied from canonical). |

## Coverage note (from the canonical build, 2026-12-17)

Only `HUGGINGFACE_TOKEN` and `GITLAB_PAT` live in Bitwarden today;
`GITHUB_PAT` and `XIAOMI_MIMO_API_KEY` sit in Muse Secure Vault
connections and report MISSING from the helper until Robert also stores
them in Bitwarden. Restream is deliberately unmapped — it is OAuth, no
raw key exists.
