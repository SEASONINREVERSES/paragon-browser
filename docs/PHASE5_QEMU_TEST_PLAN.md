# Paragon Browser — Phase 5 Live QEMU Verification Plan (Paragon OS)

This document defines the 4-gate live integration test plan for running **Paragon Browser** (`paragonbrowser.exe`, Win64 PE32+) inside **Paragon OS** (`SEASONINREVERSES/paragon-os`) under QEMU (`x86_64`), once the Bucket B OS subsystem prerequisites in `docs/PARAGON_OS_COMPAT_GAP.md` are closed.

## 1. Pre-Flight Prerequisites (Entry Gate)
Before executing Gates 1–4 in QEMU, verify all four prerequisites:
1. **Paragon OS Subsystem Closure (`apex_deps.py`):**
   - Run `python3 tools/apex_deps.py --repo-root <paragon-os> --dll-dir <paragon-browser-dir> --dll-dir <paragon-browser-dir>/browser/components <paragon-browser-dir>` against the tagged `v0.1.0-alpha` portable build.
   - Required result: `closure_complete: true` across all 16 AMD64 PE32+ binaries (0 missing OS/Win32 DLLs, 0 missing named symbols, 0 missing ordinals, and resolved MSVC 14/UCRT runtime either via M66 `.local` app-local redistributables or OS UCRT forwarders).
2. **Release Provenance & Integrity:**
   - Verify `SHA256SUMS.txt` matches `paragon-browser-win64-portable.tar.gz` from the tagged GitHub Release (`v0.1.0-alpha`).
   - Confirm `COPYING.MPL-2.0` and `UPSTREAM_PROVENANCE.md` are present inside the deployed directory (e.g., `\PARAGON\BROWSER\` or `C:\Program Files\Paragon Browser\`).
3. **Paragon OS Image Capacity & Memory:**
   - Recommended QEMU RAM: `>= 1024 MiB` (`-m 1024` or `-m 2048`) to accommodate `xul.dll` (38 MiB), `icu78.dll` (15 MiB), `gkmedias.dll` (11 MiB), `mozjs.dll` (7.5 MiB), JS heap, and software GDI backing surfaces.
   - Disk image free space: `>= 200 MiB` on the writable FAT32/ext2 partition (extracted portable payload ~110 MiB + 64 MiB bounded browser disk cache + profile directory).
4. **Networking:**
   - QEMU user-mode SLIRP networking (`-netdev user,id=net0 -device rtl8139,netdev=net0` or active Paragon OS NIC driver) verified working with DNS + TCP (`http://example.com` and TCP port 443).

## 2. Four-Gate Live Qualification Protocol

### Gate 1 — Cold Launch, Profile Init & Offline Start Page
- **Command:** Launch `paragonbrowser.exe -no-remote -profile <writable-profile-dir>` from Paragon OS (`PARAGONDESK` / `cmd`).
- **Pass Criteria:**
  - PE32+ loader resolves all 16 binaries with zero unresolved imports and zero unhandled SEH faults (M68 Lucovsky `.pdata` unwind clean).
  - First-run profile initializes cleanly (`prefs.js`, `compatibility.ini`, `places.sqlite`) with zero default-browser or rights-banner modal dialogs (`browser.shell.checkDefaultBrowser=false`, `browser.rights.3.shown=true`).
  - Main browser chrome and `chrome://branding/content/startpage.html` render legibly on the 2D software GDI/DIB framebuffer with the Paragon `P` logo and zero Moonchild / Pale Moon strings.

### Gate 2 — Internal Diagnostics & Local DOM/JS Execution
- **Actions:** Navigate via start-page quick links to `about:support`, `about:memory`, `about:config`, and `about:license`.
- **Pass Criteria:**
  - `about:support` confirms `Application Basics: Name = Paragon Browser`, `Direct2D Enabled = false`, `WebGL = disabled`, `Hardware Acceleration = disabled`.
  - `about:license` displays MPL-2.0 licensing and provenance cleanly.
  - Keyboard input (address bar typing) and mouse input (clicking links, scrolling) route cleanly through M67 per-thread input queues without UI lockups.

### Gate 3 — Live HTTP & TLS/HTTPS Navigation (SLIRP + NSS)
- **Actions:** Navigate to `http://example.com/` and `https://example.com/` (linked directly on `startpage.html`).
- **Pass Criteria:**
  - DNS resolution and TCP socket I/O succeed through `WS2_32.DLL` / `WSOCK32.DLL` forwarders.
  - `nss3.dll` + `softokn3.dll` + `freebl3.dll` + `nssckbi.dll` complete a TLS 1.2/1.3 handshake and validate the certificate chain for `https://example.com/`.
  - Page HTML/CSS renders cleanly with zero crash or hang.

### Gate 4 — Multi-Tab Stability & Clean Shutdown
- **Actions:** Open 3 concurrent tabs (`startpage.html`, `about:support`, `https://example.com/`), switch between tabs, close the window cleanly (`Alt+F4` or window close button).
- **Pass Criteria:**
  - Zero heap corruption, zero VAD/guard-page faults, and zero kernel panics under multi-tab memory load.
  - Process exits cleanly with exit code `0` (`browser.tabs.warnOnClose=false`), flushing SQLite profile state without leaving orphaned processes or locked files.

## 3. Failure Triage Protocol
- Capture Paragon OS serial log + M68 out-of-process crash dump / SEH backtrace on any fault.
- Classify failures strictly as:
  - **Browser-side (Bucket A):** Preference/chrome/branding issue → fix in `SEASONINREVERSES/paragon-browser` (keeping `paragon-uxp` engine diffs near zero).
  - **OS-side (Bucket B):** Missing/stubbed Win32/NT behavior, GDI blitting, Winsock/TLS entropy, or memory-manager edge case → report minimal reproducer to `SEASONINREVERSES/paragon-os`.
