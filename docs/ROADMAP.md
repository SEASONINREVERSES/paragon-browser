# Paragon Browser → Paragon OS Integration Roadmap (Phase 0 to Live QEMU Testing)

- **Frontend Repository:** `https://github.com/SEASONINREVERSES/paragon-browser` (branch `paragon-main`)
- **Platform Submodule:** `https://github.com/SEASONINREVERSES/paragon-uxp` (branch `paragon-main`)
- **Target OS Repository:** `https://github.com/SEASONINREVERSES/paragon-os` (`v0.5.3` published at `1d9d5b7`, M65–M68 complete)
- **License:** Mozilla Public License 2.0 (`COPYING.MPL-2.0`) — zero Chromium/Blink, zero vendoring into `paragon-os`

## Phase Status Overview

| Phase | Scope | Status | Evidence / Deliverable |
| :--- | :--- | :--- | :--- |
| **Phase 0** | Fork, MPL-2.0 Provenance, De-Brand, Rebrand to Paragon Browser + Official Logo | **DONE** | `COPYING.MPL-2.0`, `UPSTREAM_PROVENANCE.md`, `palemoon/branding/paragon/`, `8e12e4a748` |
| **Phase 1** | Minimal Win64 `.mozconfig`, Automated Windows x64 CI Build & Smoke Launch | **DONE** | `mozconfigs/paragon-win64.mozconfig`, `.github/workflows/build-win64.yml`, Run `#51550380100` (12/12 green) |
| **Phase 2** | PE32+ Import-Gap Audit (`apex_deps.py`) & Bucket A Browser-Side Trimming | **DONE** | Run `#51670374454` (12/12 green, 16 PE32+ binaries, -580 refs, -3 OS DLLs, -38 OS symbols), `docs/PARAGON_OS_COMPAT_GAP.md`, `docs/paragon_os_compat_gap_post_bucket_a.json` |
| **Phase 3** | Modular Paragon Browser Customizations (Offline Start Page, About Polish, Runtime Defaults) | **DONE** | `ea8d299ad7`, `chrome://branding/content/startpage.html`, Run `#52019194213` (12/12 green) |
| **Phase 4** | Tagged Reproducible Win64 Release (`v0.1.0-alpha`), `SHA256SUMS.txt` & `paragon-os` Manifest Handoff | **DONE** | Tagged `v0.1.0-alpha` on `paragon-uxp` + `paragon-browser`, GitHub Release + `SHA256SUMS.txt`, `docs/UPSTREAM_MANIFEST_ENTRY.json` |
| **Phase 5** | Live 4-Gate QEMU Qualification in Paragon OS | **GATED ON OS BUCKET B** | `docs/PHASE5_QEMU_TEST_PLAN.md` |

## Completed Browser-Side Phases

### Phase 0: Repository Bootstrap, Provenance & Paragon Rebrand (`DONE`)
- Mirrored upstream Pale Moon (`26ca83e5b8`) and UXP (`789efe17ec`), preserving upstream remotes and full verbatim `COPYING.MPL-2.0`.
- Rebranded both repos to `SEASONINREVERSES/paragon-browser` and `SEASONINREVERSES/paragon-uxp` (`paragon-main`), eliminated Moonchild / Pale Moon trademarks and network endpoints, and integrated the official Paragon `P` logo across all 22 PNG/ICO/BMP branding assets + `README.md` + 1280×640 Social Preview.

### Phase 1: Minimal Win64 `.mozconfig` & Automated Windows x64 Reference Build (`DONE`)
- Built automated GitHub Actions Win64 MSVC + MozillaBuild CI pipeline (`.github/workflows/build-win64.yml`) with minimal Win32 build fixes in `paragon-uxp` (`gyp_reader.py` case-insensitive `topobjdir` + `libxul.mk` non-forking `tr`/`sed`).
- Achieved first 12/12 green Win64 build, package, smoke launch, and portable artifact upload in Run `#51550380100`.

### Phase 2: Automated Import-Gap Audit & Bucket A Trimming (`DONE`)
- Audited the baseline portable package against `paragon-os` `v0.5.3` (`1d9d5b7`) using `paragon-os/tools/apex_deps.py` reconciled across all 11 `base/subsys/contracts/*.exports.json` files.
- Applied Bucket A trimming (`--disable-npapi`, `--disable-webspeech`, runtime `media.wmf.enabled=false`, and portable stripping of 32-bit `uninstall/helper.exe` + unused ANGLE/D3D9 DLLs) with zero new engine diff in `paragon-uxp`.
- Verified in green Run `#51670374454`: 16 pure AMD64 PE32+ binaries (0 32-bit PE32), -580 import refs, 3 OS DLLs eliminated (`COMCTL32`, `D3D9`, `RPCRT4`), -38 missing OS/Win32 named symbols (408 → 370), and -7.7 MB artifact footprint.

### Phase 3: Modular Paragon Customizations & Low-Footprint Tuning (`DONE`)
- Added self-contained offline-first `chrome://branding/content/startpage.html` + `startpage.css` (Paragon logo, zero-JS DuckDuckGo search, `about:*` diagnostic links, HTTP/HTTPS smoke-test links), polished `aboutDialog.css`, and added Paragon OS first-run/bounded-cache prefs (`64 MiB` disk cache, no default-browser/rights dialogs, no speculative prefetch) in `palemoon/branding/paragon/` (`ea8d299ad7`, Run `#52019194213`).

## Parallel OS-Side Dependency Gate (Owned by Paragon OS Dev Team)
- `paragon-os` `v0.5.3` (M65–M68) already delivers VAD, demand-zero `VirtualAlloc`, guard-page stacks, dynamic heaps, Section objects, `.local` app-local DLL probing, per-thread win32k input queues, GDI batching, and Lucovsky SEH `.pdata` unwind.
- Remaining Bucket B imports for `v0.5.4+` browser enablement are itemized in `docs/PARAGON_OS_COMPAT_GAP.md` and `docs/paragon_os_compat_gap_post_bucket_a.json`:
  - **8 existing Paragon OS contract DLLs** (265 symbols + 1 ordinal)
  - **15 new OS/Win32 DLLs** (105 symbols + 34 ordinals, including `WSOCK32.DLL` thin forwarder to `WS2_32.DLL`)
  - **15 MSVC 14 / UCRT redistributable DLLs** (398 symbols — app-local `.local` bundle or OS UCRT forwarders)

## Convergence & Qualification

### Phase 4: Reproducible Release Packaging & `paragon-os` Manifest Handoff (`DONE`)
- Once Run `#52019194213` finishes green, tag `v0.1.0-alpha` on `paragon-uxp` and `paragon-browser`, publish the GitHub Release (`paragon-browser-win64-portable.tar.gz`, `.zip`, `SHA256SUMS.txt`), and commit the schema-compliant `paragon-os/third_party/UPSTREAM_MANIFEST.json` entry.

### Phase 5: Live Testing in Paragon OS — QEMU 4-Gate Qualification (`GATED ON OS BUCKET B`)
- Execute the 4-gate live QEMU test plan documented in `docs/PHASE5_QEMU_TEST_PLAN.md` once `apex_deps.py` reports `closure_complete: true` against `paragon-os`.
