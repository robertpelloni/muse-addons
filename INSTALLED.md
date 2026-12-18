# INSTALLED — tools Muse has installed or staged for Robert

The durable ledger behind the Dec 17, 2026 standing rule: every tool,
CLI, MCP server, or addition Muse installs gets a row here when it
lands, with what it is and where it went. Statuses are exact —
**Installed** means verified working in place; **Staged** means the
artifact is prepared but the install itself is still gated.

| Tool | What it does | Where it lives | Version | Date | Status |
|---|---|---|---|---|---|
| libjxl tools (cjxl / djxl) | Genuine JPEG XL encode/decode for ScreenWatch frames (official libjxl binaries; roundtrip decode verified on the laptop) | Laptop — `C:\Users\hyper\bobbi-system\screenwatch\tools\` | v0.13.0 | 2026-12-17 | Installed |
| ScreenWatch suite | Per-minute screenshot capture with pHash-style dedupe, presence logging, contact sheets, 7-day retention; runs as scheduled task `BobbiScreenWatch` | Laptop — `C:\Users\hyper\bobbi-system\screenwatch\` (source: `~/workspace/screenwatch/` on the VM) | — | 2026-12-17 | Installed (task LastTaskResult 0; console-popup fix deployed same day) |
| Song-ID toolchain | Shazam-based music identification for transcription chunks — the 5-minute music-ID pass calls `chunk_id.py` and gets identified / miss / uncertain verdicts as JSON | This VM — `~/workspace/songid/` with venv at `~/workspace/tools/songid-venv/` | — | 2026-12-17 (bulk pass ran 2026-12-16) | Installed (sequential calls only; used by the transcription lanes) |
| Bitwarden CLI | Vault CLI used to exercise the env-helper's locked / unauthenticated paths during its build tests | This VM — `/tmp` only | 2026.11.2 | 2026-12-17 | **Test install only** — never logged in, no vault items touched; NOT a standing install. Robert installs the CLI per machine himself (`winget install --id Bitwarden.CLI` / `npm install -g @bitwarden/cli`) |
| digiKam installer | Photo face-clustering/indexing for the photo library (Linda casting search); XMP name write-back planned | VM staging — `~/workspace/linda-photos/staging/digiKam-9.2.0-Qt6-Win64.exe` (279.6 MB, download present) → target: pink | 9.2.0 (Qt6 Win64) | — | Staged — pink install gated on pink's SSH route |
| PhotoPrism CE (compose) | Photo library server/index, phase 2 after digiKam; originals mounted read-only, MCP wiring planned | VM staging — `~/workspace/linda-photos/staging/photoprism/docker-compose.yml` → target: pink | CE (AGPL) | — | Staged — same pink gate; Docker/WSL2 presence on pink unverified until deploy |
| muse-auto-approve submodule sync | Daily guard on the vendored `muse-auto-approve` pointer in `robertpelloni/muse-userscript`; reports to main chat only on pointer change or failure | This VM — cron `muse-auto-approve-submodule-sync` | — | 2026-12-17 | Installed / active |

## How this file grows

- A new install, staging, or removal updates this table in the same
  commit that records it — never after the fact from memory.
- A row whose facts cannot be verified from a build/install record is
  marked UNVERIFIED in its Status cell rather than filled from recall.
