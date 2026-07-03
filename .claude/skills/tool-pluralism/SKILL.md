---
name: tool-pluralism
description: Break "can't" verdicts by chaining tools. Consult this skill BEFORE reporting any capability, transfer, read, write, fetch, or format as blocked, unsupported, or impossible — e.g. a connector is text-only, an extraction truncates or garbles, a binary won't land in or return from a cloud store, a network domain is blocked, an API is rate-limited, a file "can't" be reached. Also use it whenever designing a file-logistics route between stores (Dropbox, Google Drive, OneDrive, project-knowledge panel, container, web) or any binary ingest/egress, and at the start of any session that will move files across stores. One tool's gap is another tool's job; this skill keeps the empirically tested capability matrix and the probe protocol so routes are PROVEN, not assumed.
---

# Tool Pluralism — capability-bridging playbook

**Version: v1.2 · 2026-07-02 20:29 ET** — v1.0 (R120): initial; GDrive binary bus PROVEN, Dropbox xlsx extraction falsified. v1.1 (R121): doctrine rule 7 + connector-surfacing channel. v1.2 (R122): M365 falsified for personal accounts; version discipline added (this stamp; canonical versioned md in Dropbox; the `.skill` package keeps the bare install name per skill-creator update semantics — renaming would fork the skill).

## Doctrine
1. **A blocked route is a hypothesis, not a verdict** (account rule 1.r). Falsify it by enumerating the FULL inventory below — never just the first tool tried.
2. **One tool's gap is another tool's job.** Design relays: read-where-readable → carry in the container → write-where-writable. Tools augment each other; no single-tool tunnel vision.
3. **Prove channels with minimal-payload probes** (≤5 KB, sha256 both ends) BEFORE betting a session on them. Byte-identity or it didn't happen.
4. **Tested truths only.** Every probe result — proven, falsified, or lossy — gets a dated row in the matrix. Never codify an untested route as doctrine; never re-litigate a dated falsification without a reason to think the tool changed.
5. **Ingest-where-used.** The container resets per session; heavy transfers run in the session that consumes them, at fresh budget (a ~90 KB binary ≈ ~30K tokens through a base64 channel).
6. **Canonical-store discipline is untouched.** Relays are transport, not storage authority; the project's storage policy (e.g. ADS §9: Dropbox canonical) always governs where the artifact of record lives.
7. **Never close a session on a tool-enablement note.** If a needed connector's tools aren't loaded (or a call failed on auth), surface it ONE-TAP in-chat — `search_mcp_registry` → `suggest_connectors` (Connect / Use / re-auth buttons) — or queue it as the NEXT session's first machine-side action. **Session-open tool bootstrap:** before executing any packet, enumerate the channels it requires, verify each connector's tools are actually loaded, and close gaps first. A menu hunt assigned to the user is homework.

## Full inventory to enumerate before any "can't"
Connectors (each one's READ and WRITE separately — they differ!) · project-knowledge panel · container (bash, python, full file ops) · container network allowlist (github/codeload/raw.githubusercontent, pypi, npm, api.anthropic.com — git works where APIs are rate-capped) · web_search / web_fetch · connector surfacing (`search_mcp_registry` → `suggest_connectors`: one-tap Connect/Use/re-auth in-chat) · present_files (user-mediated egress) · artifacts + API-in-artifacts (an artifact can call any connected MCP server — last-resort bridge) · the user's 30-second physical actions (panel upload, drag between synced folders) as accelerators, never dependencies.

## Capability matrix (empirical — update on every probe)
| Channel | Read | Write | Binary-safe | Status (dated) |
|---|---|---|---|---|
| Dropbox connector | text extraction; **TRUNCATES xlsx cells mid-token** | text files only (md/txt) | **NO** | falsified for long-cell recovery 2026-07-02 (ProvenanceAudit probe); text CRUD proven 2026-07-02 |
| Google Drive connector | `download_file_content` → base64 | `create_file(base64Content, disableConversionToGoogleType=true)` | **YES — PROVEN** | 512 B round-trip byte-identical, sha256 `9a3368fd…eb4b09`, 2026-07-02; xlsx-mime path self-verifies at first production use (every transfer hash-checks) |
| Project-knowledge panel | true binary at /mnt/project; selective openpyxl reads ≈ zero context | — (user uploads) | YES | standing — the premium ingest route |
| present_files | — | outputs → user drops into canonical | YES (user-mediated) | standing; **an artifact does not exist until confirmed in the store by listing** |
| Container bash + network | git clone (OpenITI blobless sparse-checkout), pypi/npm | any in-container file op | YES in-container | standing; cloud-store domains NOT on allowlist |
| Dropbox `download_link` | single-use temp URL | — | n/a | untested as ingest (URL-provenance + single-use caveats) |
| web_fetch | pages; PDFs (base64 option) | — | PDFs yes; other binaries | unproven — probe before relying |
| Microsoft 365 / OneDrive | — | — | — | **FALSIFIED 2026-07-02 (this account):** connector accepts work/school (Entra ID) accounts only — a personal paid M365 account cannot authenticate (IO connect attempt). Dropped from the session-open bootstrap; do not re-surface; revisit only if personal-account support ships |
| Artifacts + API | any connected MCP callable from an artifact | same | ? | exotic bridge; use when direct tools are exhausted |

## Standard recipes
- **BINARY OUT** (container → world): save → `present_files` (user drops to canonical) — AND, when a future session must retrieve it machine-side, ALSO base64 → Google Drive `create_file` into **`Claude Relay Bus/`** (transient buffer, not canonical; contents disposable). Weigh the base64 token cost before auto-relaying large files.
- **BINARY IN** (store → container): (a) **panel** — preferred, near-zero context; (b) **Relay Bus** — `download_file_content` → `base64 -d` → sha256-verify → use; (c) for a Dropbox-only binary, the bridge is one user drag (to panel or Relay Bus) — an accelerator, offered with both options costed.
- **TEXT CRUD**: cloud-store connector direct (Dropbox proven), honoring the user's standing write policy.
- **CORPUS**: git blobless sparse-checkout, never a rate-capped API.
- **WEB**: web_fetch for pages/PDFs; obey URL-provenance; token-limit large fetches.

## Probe protocol
Minimal payload (≤5 KB) with known sha256 → through the channel → hash at the far end → dated matrix row → only then scale. Every production transfer also hash-verifies, so scale use is continuously self-probing.

## Failure handling
On a lossy/failed probe: record the falsification with date, move to the next channel in the inventory, and surface to the user only the working route plus what was tried — results and choices, never homework.
