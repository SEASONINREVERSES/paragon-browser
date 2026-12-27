# Paragon Browser `v0.1.0-alpha` — First Reproducible Win64 Portable Release

First tagged, reproducible Win64 (`x86_64` PE32+) portable alpha release of **Paragon Browser**, an unbranded MPL-2.0 fork of the Unified XUL Platform (UXP / Goanna) paired with the comm-central browser frontend, built for **Paragon OS** (`SEASONINREVERSES/paragon-os`).

## Provenance & Source Pin
- **Frontend Tag / Source Build Commit:** `SEASONINREVERSES/paragon-browser` @ `v0.1.0-alpha` (binary build commit `ea8d299ad72d68b2a58ee890bdb3865ba8a3187e`)
- **Platform Submodule Tag / Commit:** `SEASONINREVERSES/paragon-uxp` @ `v0.1.0-alpha` (`6ed82d1e8a6279c2c4a4b0c57eb000f99c35e641`)
- **Verified CI Build:** GitHub Actions Win64 CI [Run #52019194213](https://github.com/SEASONINREVERSES/paragon-browser/actions/runs/52019194213) (12/12 steps green, Windows Server 2022 x64 smoke launch verified)
- **License:** Mozilla Public License 2.0 (`COPYING.MPL-2.0`, SHA-256 `fab3dd6bdab226f1c08630b1dd917e11fcb4ec5e1e020e2c16f83a0a13863e85`) — zero Chromium/Blink, zero Moonchild / Pale Moon trademarks or network endpoints.

## Release Artifacts & SHA-256 Checksums
| Artifact | Format | SHA-256 |
| :--- | :--- | :--- |
| `paragon-browser-win64-portable.tar.gz` | Portable tarball (45 MiB) | `1917595d1da546e1357779c44fd055b96e1751eb28668cc88352ad335994153f` |
| `paragon-browser-win64-portable.zip` | Portable zip (46 MiB) | `b4abb793dc386c716060b8cad3a03e36f7122731b9371cb7654e54cc8f3fa7b1` |
| `SHA256SUMS.txt` | Verification manifest | Included in release assets |

## Highlights (Phases 0–4)
- **Complete Paragon Branding & Official Artwork:** Full Paragon `P` logo integrated across all 22 PNG/ICO/BMP branding assets (multi-res 16–256px Windows `.ico` icons, VisualElements tiles, about-dialog and wizard assets) with clean Win32 `VersionInfo` metadata.
- **Bucket A Import & Footprint Trimming:** Pure 16-binary AMD64 PE32+ portable package (0 32-bit binaries; eliminated `uninstall/helper.exe`, `d3dcompiler_47.dll`, `libEGL.dll`, `libGLESv2.dll`, `plugin-container.exe`, `plugin-hang-ui.exe`), cutting 580 PE import references, 3 OS DLLs (`COMCTL32`, `D3D9`, `RPCRT4`), and 38 missing OS/Win32 symbols. All 16 binaries carry valid `.pdata` unwind tables (M68 Lucovsky SEH compatible) and base relocations.
- **Phase 3 Offline-First Paragon Customizations:** Self-contained `chrome://branding/content/startpage.html` (Paragon logo, zero-JS DuckDuckGo search, `about:*` diagnostic links, HTTP/HTTPS smoke-test links), software-GDI rendering defaults, WMF disabled at runtime, and bounded 64 MiB disk cache.
- **Paragon OS Integration Handoff:**
  - Compatibility gap & Bucket B OS subsystem spec: `docs/PARAGON_OS_COMPAT_GAP.md` & `docs/paragon_os_compat_gap_post_bucket_a.json`
  - Schema-compliant `paragon-os/third_party/UPSTREAM_MANIFEST.json` entry: `docs/UPSTREAM_MANIFEST_ENTRY.json`
  - Phase 5 live 4-gate QEMU verification runbook: `docs/PHASE5_QEMU_TEST_PLAN.md`
