# Paragon Browser — Paragon OS Win64 Compatibility Gap Report (Phase 2 Complete)

- **Post-Bucket-A Browser Commit:** `9dffb44465174486f4ab817fa14867ee7b376c9c` (`paragon-main`)
- **Paragon UXP Submodule:** `6ed82d1e8a6279c2c4a4b0c57eb000f99c35e641` (`paragon-main`, zero new engine diff)
- **Verified Trimmed Artifact:** Win64 CI Run `#51670374454` (`paragon-browser-win64-portable`, 12/12 steps green, 93,426,729 bytes)
  - `paragon-browser-win64-portable.zip` (46 MiB) SHA-256: `903a9a13c0115abead917b660e371470708947c6f2283b501c69e5dd105b51b8`
  - `paragon-browser-win64-portable.tar.gz` (45 MiB) SHA-256: `a6c4eab864825c84d71e61ac687091079db551938589c450842084e19e89f92a`
- **Paragon OS Reference:** `SEASONINREVERSES/paragon-os` `v0.5.3` (`1d9d5b7`, M65–M68 complete)
- **Machine-Readable Reports:** `docs/paragon_os_compat_gap_post_bucket_a.json` (trimmed) & `docs/paragon_os_compat_gap_baseline.json` (baseline)

## 0.2 Verified Post-CRT Audit (CI Run `#52411134189` vs. Paragon OS `v0.5.4` `6b11408`, M71)

- **Audited Artifact:** Win64 CI [Run `#52411134189`](https://github.com/SEASONINREVERSES/paragon-browser/actions/runs/52411134189) (12/12 green, built from `c2a728b74161a61f78b4f20eed291fa7041a6a78`)
  - `paragon-browser-win64-portable.tar.gz` (`47,196,448` bytes, +1.0 MB vs `v0.1.0-alpha`) SHA-256: `f3526f002a1189c784ee61bbdc5de90a4cfbc727c4f85f9706258c27271b7b9c`
  - `paragon-browser-win64-portable.zip` (`48,549,509` bytes, +1.1 MB vs `v0.1.0-alpha`) SHA-256: `c476332da8cf9ba5aec9da8e30ac351bb0334f95d8e4119adc05783d4c24f2a6`
- **Paragon OS Reference:** `SEASONINREVERSES/paragon-os` `main` @ `6b11408` (`M71`, reconciled against all 11 `base/subsys/contracts/*.exports.json` files — unchanged from `a4e728c` M69)
- **Machine-Readable Report:** `docs/paragon_os_compat_gap_post_crt.json`
- **Key Verified Findings:**
  - **35 AMD64 PE32+ binaries audited** (16 browser PEs + `msvcp140.dll`, `vcruntime140.dll`, `vcruntime140_1.dll`, `ucrtbase.dll` + 15 `api-ms-win-crt-*.dll` forwarders; 5,805 checked import refs). All 20 code-bearing PEs carry valid `.pdata` and `.reloc` tables (only the 15 pure export-forwarder `api-ms-win-crt-*.dll` stubs omit code/`.pdata`/`.reloc`).
  - **MSVC 14 / UCRT missing symbols: `398 → 0` (0 missing CRT DLLs).** All 15 imported CRT/UCRT DLLs resolve 100% app-locally.
  - **Transitive `KERNEL32.DLL` imports from `msvcp140.dll` / `vcruntime140*.dll`:** **+25 symbols** (`92 → 117`), bringing direct non-API-set OS/Win32 missing named symbols to **393** (+ 35 ordinals across 23 OS DLLs):
    - `CloseThreadpoolTimer`, `CloseThreadpoolWait`, `CloseThreadpoolWork`, `CreateEventExW`, `CreateSemaphoreExW`, `CreateSymbolicLinkW`, `CreateThreadpoolTimer`, `CreateThreadpoolWait`, `CreateThreadpoolWork`, `FlushProcessWriteBuffers`, `FreeLibraryWhenCallbackReturns`, `GetCurrentProcessorNumber`, `GetExitCodeThread`, `GetStringTypeW`, `InitOnceExecuteOnce`, `InitializeCriticalSectionEx`, `LCMapStringEx`, `RtlCaptureStackBackTrace`, `RtlPcToFileHeader`, `RtlUnwind`, `SetFileInformationByHandle`, `SetThreadpoolTimer`, `SetThreadpoolWait`, `SubmitThreadpoolWork`, `WaitForThreadpoolTimerCallbacks`.
  - **Transitive `ucrtbase.dll` API-set imports (`29` `API-MS-WIN-CORE-*-L1-*.DLL` DLLs, `143` unique symbols):**
    - **106 of 143 (74%)** are already exported by Paragon OS's `KERNEL32.DLL`/`NTDLL.DLL` contracts.
    - **17** are already counted in the 117-symbol `KERNEL32.DLL` gap list above.
    - Only **20** are genuinely new `KERNEL32`-family symbols: `Beep`, `EnumSystemLocalesW`, `FlsAlloc`, `FlsFree`, `FlsGetValue`, `FlsSetValue`, `FreeLibraryAndExitThread`, `GetConsoleCP`, `GetDiskFreeSpaceW`, `GetNumberOfConsoleInputEvents`, `GetOEMCP`, `HeapQueryInformation`, `IsThreadAFiber`, `IsValidLocale`, `PeekConsoleInputA`, `ReadConsoleInputW`, `ReadConsoleW`, `SetConsoleCtrlHandler`, `SetLocalTime`, `SetStdHandle`.
  - **Net Closure Summary for Paragon OS M72+:** Adding a single PE-loader API-set redirect (`api-ms-win-core-*` → `KERNEL32.DLL`/`NTDLL.DLL`) collapses all 29 API-set DLLs into `KERNEL32.DLL`, leaving a **true net total of 413 unique OS/Win32 named symbols + 35 ordinals** (down from 766 total named symbols prior to CRT bundling — a **-353 symbol / -46% net reduction**).

## 0.1 Re-Audit Against Paragon OS `v0.5.4` (`a4e728c`, M69) & App-Local CRT Bundling

- **Audited Release:** `paragon-browser` `v0.1.0-alpha` (`paragon-browser-win64-portable.tar.gz`, 16 AMD64 PE32+ binaries, 5,376 checked import refs)
- **Paragon OS Reference:** `SEASONINREVERSES/paragon-os` `main` @ `a4e728c` (`M69: Pre-Flight win32k & SHELL32 Styling Floor`, reconciled against all 11 `base/subsys/contracts/*.exports.json` files)
- **Bucket B Contract Closure (`v0.5.3` `1d9d5b7` → `v0.5.4` `a4e728c`):**
  - `ADVAPI32.DLL`: **30 → 28** (**-2 symbols closed:** `RegCreateKeyExW` and `RegSetValueExW`, added in `m68.3`).
  - `NTDLL.DLL` (`NtQueryKlogRecords`, `m68.3b`) and `SHELL32.DLL` (`Shell_NotifyIconA/W`, `m69`) were added to Paragon OS contracts but are not statically imported by Paragon Browser.
  - **Updated Remaining OS/Win32 Gap:** **368 named symbols** (down from 370) + **35 ordinals** across **23 OS DLLs** (8 existing contracts: `KERNEL32` 92, `USER32` 67, `GDI32` 52, `ADVAPI32` 28, `SHELL32` 13 + ord 190, `IPHLPAPI` 5, `CRYPT32` 3, `WS2_32` 3; 15 new OS DLLs: 105 named + 34 ordinals).
- **App-Local MSVC 14 / UCRT Bundling:**
  - `.github/workflows/build-win64.yml` now stages x64 `msvcp140.dll`, `vcruntime140.dll`, `vcruntime140_1.dll`, `ucrtbase.dll`, and `api-ms-win-crt-*.dll` directly into the portable package prior to the Windows x64 smoke launch.
  - This closes the **398 MSVC 14 / UCRT static imports (15 DLLs)** via Paragon OS M66 `.local` app-local DLL probing with zero diff in `paragon-uxp`. (Transitive `KERNEL32`/`NTDLL` imports from the bundled CRT DLLs will be recorded via `apex_deps.py` once the CI artifact completes.)

## 0. Phase 2 Bucket A Trimming Delta (Baseline Run `#51550380100` vs. Trimmed Run `#51670374454`)

| Metric | Baseline (`10dc4a4f61`) | Post-Bucket-A (`9dffb44465`) | Delta |
| :--- | ---: | ---: | ---: |
| AMD64 PE32+ binaries | 21 (+1 32-bit PE32) | 16 (0 32-bit PE32) | -5 PE32+, -1 PE32 |
| Portable archive (`.tar.gz` / `.zip`) | 48 MiB / 49 MiB | 45 MiB / 46 MiB | -3 MiB compressed (-7.7 MB artifact) |
| Total checked PE import references | 5,956 | 5,376 | -580 |
| MSVC 14 / UCRT redistributable symbols (15 DLLs) | 408 | 398 | -10 |
| OS/Win32 DLLs with gaps | 26 | 23 | -3 (`COMCTL32`, `D3D9`, `RPCRT4` eliminated) |
| Truly missing OS/Win32 named symbols | 408 | 370 | -38 |
| Missing OS/Win32 ordinal imports | 35 | 35 | 0 (30 `WSOCK32`, 3 `OLEAUT32`, 1 `SHELL32`, 1 `UXTHEME`) |

**Per-DLL reductions achieved purely on the browser side (zero `paragon-uxp` engine diff):**
- `KERNEL32.DLL`: 109 → **92** (-17)
- `USER32.DLL`: 75 → **67** (-8)
- `ADVAPI32.DLL`: 35 → **30** (-5)
- `D3D9.DLL`: 5 → **0** (-5, eliminated)
- `COMCTL32.DLL`: 1 → **0** (-1, eliminated)
- `RPCRT4.DLL`: 1 → **0** (-1, eliminated)
- `SHLWAPI.DLL`: 6 → **5** (-1)

**Binaries eliminated from portable package:** `uninstall/helper.exe` (32-bit PE32), `d3dcompiler_47.dll`, `libEGL.dll`, `libGLESv2.dll`, `plugin-container.exe`, `plugin-hang-ui.exe`. All 16 remaining PE32+ binaries pass `apex_deps.py` directly on the unpacked directory with zero exclusions and carry valid `.pdata` unwind tables and base relocations.

### Final Bucket B Handoff Summary for Paragon OS (`v0.5.4+` Browser Enablement)
- **Existing Paragon OS Contract DLLs (8 DLLs, 265 named symbols + 1 ordinal):** `KERNEL32.DLL` (92), `USER32.DLL` (67), `GDI32.DLL` (52), `ADVAPI32.DLL` (30), `SHELL32.DLL` (13 + ord 190), `IPHLPAPI.DLL` (5), `CRYPT32.DLL` (3), `WS2_32.DLL` (3).
- **New Win32 Subsystem DLLs (15 DLLs, 105 named symbols + 34 ordinals):** `OLE32.DLL` (22), `WINMM.DLL` (19), `IMM32.DLL` (17), `UXTHEME.DLL` (12 + ord 47), `DWMAPI.DLL` (10), `SHLWAPI.DLL` (5), `SETUPAPI.DLL` (5), `USP10.DLL` (5), `VERSION.DLL` (3), `USERENV.DLL` (2), `WINTRUST.DLL` (2), `WTSAPI32.DLL` (2), `MSIMG32.DLL` (1), `OLEAUT32.DLL` (3 ordinals), `WSOCK32.DLL` (30 ordinals — thin forwarder to existing `WS2_32.DLL`).
- **MSVC 14 / UCRT Runtime (15 DLLs, 398 symbols):** Resolved either by bundling app-local redistributable DLLs (using Paragon OS M66 `.local` app-local DLL probing) or by providing thin `api-ms-win-crt-*` → `MSVCRT.DLL` forwarders in Paragon OS.

---

## Baseline Audit Details (Run `#51550380100`)

- **Paragon Browser Commit:** `10dc4a4f61f8fb82052a702309510533698614df` (`paragon-main`)
- **Paragon UXP Submodule:** `6ed82d1e8a6279c2c4a4b0c57eb000f99c35e641` (`paragon-main`)
- **Source Artifact:** Win64 CI Run `#51550380100` (`paragon-browser-win64-portable`, 12/12 steps green)
  - `paragon-browser-win64-portable.zip` SHA-256: `59c2b39a5af2548945ffe3984a32b6386dec212845d87aa9179b0c4a437c3744`
  - `paragon-browser-win64-portable.tar.gz` SHA-256: `034d69b89ea911fbc5cd7a48efbff938dbb0dd66838cdb0d6be9966edd54bc15`
- **Paragon OS Reference:** `SEASONINREVERSES/paragon-os` `main` @ `444a572` (M65–M68 merged, v0.5.3 RC)
- **Audit Tool:** `paragon-os/tools/apex_deps.py` reconciled against all 11 `base/subsys/contracts/*.exports.json` files
- **Machine-Readable Baseline:** `docs/paragon_os_compat_gap_baseline.json`

## 1. Executive Summary

| Metric | Baseline Count |
| :--- | ---: |
| Audited AMD64 PE32+ binaries | 21 |
| Excluded 32-bit PE32 binaries (`uninstall/helper.exe`) | 1 (Bucket A: drop from portable) |
| Total checked PE import references | 5956 |
| MSVC 14 / Universal CRT redistributable DLLs | 15 DLLs (408 symbols) |
| OS/Win32 DLLs with missing exports (already in Paragon OS contracts) | 8 DLLs |
| OS/Win32 DLLs not yet present in Paragon OS contracts | 18 DLLs (1 Bucket A removable: `D3D9.DLL`) |
| Truly missing OS/Win32 named symbols (excluding UCRT/MSVC140) | 408 |
| Truly missing OS/Win32 ordinal imports | 35 (30 in `WSOCK32.DLL`, 3 `OLEAUT32.DLL`, 1 `SHELL32.DLL`, 1 `UXTHEME.DLL`) |
| Symbols already in Paragon OS contracts (not loaded by default `apex_deps.py`) | 20 |

All 21 PE32+ binaries carry valid `.pdata` unwind tables (`has_pdata: true`, aligning with Paragon OS M68 Lucovsky SEH) and base relocations (`has_reloc: true`).

## 2. Bucket A — Browser-Side Build & Packaging Trimming (Zero OS Changes)

Items eliminable or self-contained directly in `paragon-browser` (`mozconfigs/paragon-win64.mozconfig` and portable packaging):

1. **Remove 32-bit NSIS uninstaller (`uninstall/helper.exe`):** `uninstall/helper.exe` is an x86 PE32 binary (`0x014C`). Exclude `uninstall/` when staging the portable archive (or disable installer packaging in portable mode).
2. **Eliminate Direct3D 9 / ANGLE (`D3D9.DLL`, `d3dcompiler_47.dll`, `libEGL.dll`, `libGLESv2.dll`):** Only `LIBGLESV2.DLL` imports `D3D9.DLL` (5 symbols). Paragon OS uses software GDI/DIB rendering (`layers.acceleration.disabled=true`, `gfx.direct2d.disabled=true`, `webgl.disabled=true`); evaluating `--disable-webgl` / `--disable-angle` removes `D3D9.DLL` plus ~7 MiB of unused ANGLE/D3DCompiler binaries.
3. **Evaluate optional media/hardware/plugin modules:** Trim unused Win32 subsystems via `.mozconfig` (`--disable-gamepad`, `--disable-webspeech`, `--disable-directshow`, `--disable-wmf`, `--disable-parental-controls`, `--disable-accessibility`) to measure reduction in `WINMM.DLL`, `SETUPAPI.DLL`, `OLE32.DLL`, `OLEAUT32.DLL`, and `gkmedias.dll`/`mozavcodec.dll` imports.
4. **MSVC 14 / Universal CRT (`MSVCP140.DLL`, `VCRUNTIME140.DLL`, `VCRUNTIME140_1.DLL`, 12 `API-MS-WIN-CRT-*-L1-1-0.DLL` — 408 symbols):** Coordinate with Paragon OS on whether to bundle app-local redistributable CRT DLLs (leveraging M66 `.local` app-local DLL probing) or provide thin UCRT-to-`MSVCRT.DLL` forwarders in Paragon OS.

## 3. Bucket B — Paragon OS Subsystem Import Gaps (Reconciled Against `444a572`)

### 3.1 Existing Paragon OS Contract DLLs Needing Additional Exports

| DLL | Missing Named Symbols | Missing Ordinals | Already in Contract | Importing Browser Binaries |
| :--- | ---: | ---: | ---: | :--- |
| `KERNEL32.DLL` | 109 | 0 | 0 | `BROWSERCOMPS.DLL`, `D3DCOMPILER_47.DLL`, `FREEBL3.DLL`, `GKMEDIAS.DLL`, `HUNSPELL.DLL`, `ICU78.DLL` (+more) |
| `USER32.DLL` | 75 | 0 | 0 | `BROWSERCOMPS.DLL`, `LIBGLESV2.DLL`, `PLUGIN-HANG-UI.EXE`, `XUL.DLL` |
| `GDI32.DLL` | 52 | 0 | 0 | `GKMEDIAS.DLL`, `XUL.DLL` |
| `ADVAPI32.DLL` | 35 | 0 | 12 | `D3DCOMPILER_47.DLL`, `FREEBL3.DLL`, `GKMEDIAS.DLL`, `ICU78.DLL`, `MOZJS.DLL`, `NSS3.DLL` (+more) |
| `SHELL32.DLL` | 13 | 1 | 4 | `BROWSERCOMPS.DLL`, `XUL.DLL` |
| `IPHLPAPI.DLL` | 5 | 0 | 1 | `XUL.DLL` |
| `CRYPT32.DLL` | 3 | 0 | 3 | `XUL.DLL` |
| `WS2_32.DLL` | 3 | 0 | 0 | `NSS3.DLL`, `XUL.DLL` |

### 3.2 Win32 DLLs Not Yet Present in Paragon OS Contracts

| DLL | Missing Named Symbols | Missing Ordinals | Classification | Importing Browser Binaries |
| :--- | ---: | ---: | :--- | :--- |
| `OLE32.DLL` | 22 | 0 | Bucket B (Win32 DLL) | `GKMEDIAS.DLL`, `XUL.DLL` |
| `WINMM.DLL` | 19 | 0 | Bucket B (Win32 DLL) | `GKMEDIAS.DLL`, `MOZJS.DLL`, `NSS3.DLL`, `XUL.DLL` |
| `IMM32.DLL` | 17 | 0 | Bucket B (Win32 DLL) | `XUL.DLL` |
| `UXTHEME.DLL` | 12 | 1 | Bucket B (Win32 DLL) | `XUL.DLL` |
| `DWMAPI.DLL` | 10 | 0 | Bucket B (Win32 DLL) | `XUL.DLL` |
| `SHLWAPI.DLL` | 6 | 0 | Bucket B (Win32 DLL) | `BROWSERCOMPS.DLL`, `XUL.DLL` |
| `D3D9.DLL` | 5 | 0 | Bucket A (ANGLE/D3D9) | `LIBGLESV2.DLL` |
| `SETUPAPI.DLL` | 5 | 0 | Bucket B (Win32 DLL) | `XUL.DLL` |
| `USP10.DLL` | 5 | 0 | Bucket B (Win32 DLL) | `GKMEDIAS.DLL`, `XUL.DLL` |
| `VERSION.DLL` | 3 | 0 | Bucket B (Win32 DLL) | `XUL.DLL` |
| `USERENV.DLL` | 2 | 0 | Bucket B (Win32 DLL) | `XUL.DLL` |
| `WINTRUST.DLL` | 2 | 0 | Bucket B (Win32 DLL) | `XUL.DLL` |
| `WTSAPI32.DLL` | 2 | 0 | Bucket B (Win32 DLL) | `XUL.DLL` |
| `COMCTL32.DLL` | 1 | 0 | Bucket B (Win32 DLL) | `PLUGIN-HANG-UI.EXE` |
| `MSIMG32.DLL` | 1 | 0 | Bucket B (Win32 DLL) | `GKMEDIAS.DLL`, `XUL.DLL` |
| `RPCRT4.DLL` | 1 | 0 | Bucket B (Win32 DLL) | `D3DCOMPILER_47.DLL` |
| `WSOCK32.DLL` | 0 | 30 | Bucket B (NSPR/NSS sockets) | `NSS3.DLL`, `XUL.DLL` |
| `OLEAUT32.DLL` | 0 | 3 | Bucket B (Win32 DLL) | `XUL.DLL` |

## 4. Full Missing Symbol Inventory (Non-CRT OS/Win32 DLLs)

### `KERNEL32.DLL` (109 symbols)
- **Missing named symbols:** `AcquireSRWLockExclusive`, `AllocConsole`, `AreFileApisANSI`, `AttachConsole`, `CancelIo`, `CompareFileTime`, `CopyFileExW`, `DebugBreak`, `DisableThreadLibraryCalls`, `EnumSystemLocalesW`, `FlsAlloc`, `FlsFree`, `FlsGetValue`, `FlsSetValue`, `FlushViewOfFile`, `GetComputerNameA`, `GetConsoleScreenBufferInfo`, `GetCurrencyFormatEx`, `GetDateFormatEx`, `GetDiskFreeSpaceA`, `GetEnvironmentVariableA`, `GetEnvironmentVariableW`, `GetFileAttributesExA`, `GetLocaleInfoEx`, `GetLogicalDriveStringsW`, `GetNumberFormatEx`, `GetOEMCP`, `GetProcessHeaps`, `GetProfileStringW`, `GetShortPathNameW`, `GetStringTypeW`, `GetSystemDefaultLCID`, `GetSystemDefaultLangID`, `GetTempFileNameA`, `GetTempFileNameW`, `GetTempPathA`, `GetTimeFormatEx`, `GetVersionExW`, `GetVolumeInformationA`, `GetWindowsDirectoryW`, `GlobalFree`, `GlobalMemoryStatus`, `GlobalMemoryStatusEx`, `GlobalReAlloc`, `HeapCompact`, `HeapLock`, `HeapUnlock`, `HeapValidate`, `HeapWalk`, `InitOnceBeginInitialize`, `InitOnceComplete`, `InitializeConditionVariable`, `InitializeCriticalSectionEx`, `InitializeSListHead`, `InitializeSRWLock`, `InterlockedFlushSList`, `InterlockedPopEntrySList`, `InterlockedPushEntrySList`, `IsValidLocale`, `IsWow64Process`, `K32EnumProcessModules`, `K32GetModuleFileNameExW`, `K32GetProcessImageFileNameW`, `K32GetProcessMemoryInfo`, `K32QueryWorkingSet`, `LCIDToLocaleName`, `LoadLibraryExA`, `LoadLibraryExW`, `LocaleNameToLCID`, `LockFile`, `LockFileEx`, `MapViewOfFileEx`, `OpenSemaphoreA`, `OpenThread`, `QueueUserAPC`, `ReadConsoleW`, `ReadDirectoryChangesW`, `ReleaseSRWLockExclusive`, `ResolveLocaleName`, `RtlDeleteFunctionTable`, `RtlPcToFileHeader`, `SearchPathW`, `SetConsoleTextAttribute`, `SetCriticalSectionSpinCount`, `SetDllDirectoryW`, `SetEnvironmentVariableW`, `SetFileAttributesW`, `SetNamedPipeHandleState`, `SetProcessShutdownParameters`, `SetStdHandle`, `SetThreadExecutionState`, `SetThreadIdealProcessor`, `SignalObjectAndWait`, `SleepConditionVariableSRW`, `SystemTimeToTzSpecificLocalTime`, `TryAcquireSRWLockExclusive`, `UnlockFile`, `UnlockFileEx`, `VerSetConditionMask`, `VerifyVersionInfoA`, `VerifyVersionInfoW`, `VirtualAllocEx`, `VirtualFreeEx`, `VirtualProtectEx`, `WakeAllConditionVariable`, `WakeConditionVariable`, `lstrcatW`, `lstrcmpiA`, `lstrcmpiW`

### `USER32.DLL` (75 symbols)
- **Missing named symbols:** `ActivateKeyboardLayout`, `AnimateWindow`, `BeginDeferWindowPos`, `CallWindowProcW`, `CreateWindowExA`, `DdeAccessData`, `DdeCmpStringHandles`, `DdeCreateDataHandle`, `DdeCreateStringHandleA`, `DdeFreeStringHandle`, `DdeInitializeW`, `DdeNameService`, `DdeQueryStringW`, `DdeUnaccessData`, `DdeUninitialize`, `DefWindowProcA`, `DeferWindowPos`, `DialogBoxParamW`, `DrawEdge`, `DrawFocusRect`, `DrawFrameControl`, `EndDeferWindowPos`, `EndDialog`, `EnumChildWindows`, `EnumDisplayDevicesA`, `EnumDisplaySettingsA`, `EnumThreadWindows`, `EqualRect`, `FindWindowExW`, `FindWindowW`, `FrameRect`, `GetClassLongPtrW`, `GetClassNameW`, `GetGUIThreadInfo`, `GetKeyboardLayoutNameW`, `GetLastInputInfo`, `GetMessagePos`, `GetMessageTime`, `GetPropW`, `GetTopWindow`, `GetWindowLongPtrA`, `GetWindowRgn`, `GetWindowRgnBox`, `InSendMessage`, `InSendMessageEx`, `InflateRect`, `IntersectRect`, `LoadKeyboardLayoutA`, `MapVirtualKeyExW`, `MapWindowPoints`, `MonitorFromRect`, `PtInRect`, `RedrawWindow`, `RemovePropW`, `ReplyMessage`, `SendDlgItemMessageW`, `SendInput`, `SendMessageA`, `SendNotifyMessageW`, `SetClassLongA`, `SetClassLongPtrW`, `SetDlgItemTextW`, `SetKeyboardState`, `SetPropW`, `SetRect`, `SetRectEmpty`, `SetSysColors`, `SetWinEventHook`, `SetWindowLongPtrA`, `SetWindowTextA`, `ShowCursor`, `ToUnicodeEx`, `UnloadKeyboardLayout`, `ValidateRect`, `WindowFromDC`

### `GDI32.DLL` (52 symbols)
- **Missing named symbols:** `AbortDoc`, `BeginPath`, `CloseFigure`, `CreateDIBitmap`, `CreateICW`, `CreatePatternBrush`, `CreateRectRgnIndirect`, `EndDoc`, `EndPage`, `EndPath`, `ExtCreatePen`, `ExtCreateRegion`, `ExtEscape`, `ExtSelectClipRgn`, `FillPath`, `GetCharWidth32A`, `GetCharWidthI`, `GetClipRgn`, `GetCurrentObject`, `GetFontUnicodeRanges`, `GetGlyphIndicesW`, `GetGraphicsMode`, `GetICMProfileW`, `GetOutlineTextMetricsA`, `GetPixel`, `GetRandomRgn`, `GetRegionData`, `GetTextExtentPointI`, `GetTextMetricsA`, `GetViewportOrgEx`, `GetWorldTransform`, `LineTo`, `ModifyWorldTransform`, `MoveToEx`, `PolyBezierTo`, `RestoreDC`, `SaveDC`, `SelectClipPath`, `SetBrushOrgEx`, `SetMapMode`, `SetMiterLimit`, `SetPixel`, `SetPolyFillMode`, `SetStretchBltMode`, `SetViewportOrgEx`, `StartDocW`, `StartPage`, `StretchBlt`, `StretchDIBits`, `StrokePath`, `UnrealizeObject`, `WidenPath`

### `ADVAPI32.DLL` (35 symbols)
- **Missing named symbols:** `AddAccessAllowedAce`, `AllocateAndInitializeSid`, `ConvertSidToStringSidW`, `CopySid`, `CreateProcessAsUserW`, `CreateWellKnownSid`, `CryptCreateHash`, `CryptDestroyHash`, `CryptGetHashParam`, `CryptHashData`, `FreeSid`, `GetLengthSid`, `GetNamedSecurityInfoW`, `GetTokenInformation`, `GetTraceLoggerHandle`, `InitializeAcl`, `InitializeSecurityDescriptor`, `LookupAccountNameW`, `OpenProcessToken`, `RegCreateKeyExW`, `RegDeleteKeyW`, `RegDeleteValueW`, `RegEnumKeyExA`, `RegEnumKeyExW`, `RegEnumValueW`, `RegQueryInfoKeyW`, `RegSetValueExW`, `RegisterTraceGuidsW`, `SetEntriesInAclW`, `SetNamedSecurityInfoW`, `SetSecurityDescriptorDacl`, `SetSecurityDescriptorGroup`, `SetSecurityDescriptorOwner`, `TraceEvent`, `UnregisterTraceGuids`

### `OLE32.DLL` (22 symbols)
- **Missing named symbols:** `CLSIDFromString`, `CoCreateFreeThreadedMarshaler`, `CoCreateGuid`, `CoCreateInstance`, `CoInitialize`, `CoInitializeEx`, `CoInitializeSecurity`, `CoTaskMemAlloc`, `CoTaskMemFree`, `CoUninitialize`, `DoDragDrop`, `OleDuplicateData`, `OleFlushClipboard`, `OleGetClipboard`, `OleInitialize`, `OleQueryLinkFromData`, `OleSetClipboard`, `OleUninitialize`, `PropVariantClear`, `RegisterDragDrop`, `ReleaseStgMedium`, `RevokeDragDrop`

### `WINMM.DLL` (19 symbols)
- **Missing named symbols:** `PlaySoundW`, `timeBeginPeriod`, `timeEndPeriod`, `timeGetTime`, `waveInGetDevCapsA`, `waveInGetNumDevs`, `waveInMessage`, `waveOutClose`, `waveOutGetDevCapsA`, `waveOutGetNumDevs`, `waveOutGetPosition`, `waveOutMessage`, `waveOutOpen`, `waveOutPause`, `waveOutPrepareHeader`, `waveOutReset`, `waveOutRestart`, `waveOutUnprepareHeader`, `waveOutWrite`

### `IMM32.DLL` (17 symbols)
- **Missing named symbols:** `ImmAssociateContextEx`, `ImmGetCompositionFontW`, `ImmGetCompositionStringA`, `ImmGetCompositionStringW`, `ImmGetContext`, `ImmGetDefaultIMEWnd`, `ImmGetDescriptionW`, `ImmGetIMEFileNameW`, `ImmGetOpenStatus`, `ImmGetProperty`, `ImmGetVirtualKey`, `ImmNotifyIME`, `ImmReleaseContext`, `ImmSetCandidateWindow`, `ImmSetCompositionFontW`, `ImmSetCompositionWindow`, `ImmSetOpenStatus`

### `SHELL32.DLL` (13 symbols, 1 ordinals)
- **Missing ordinals:** `190`
- **Missing named symbols:** `DragQueryFileW`, `SHAddToRecentDocs`, `SHGetFileInfoW`, `SHGetKnownFolderPath`, `SHGetPathFromIDListW`, `SHGetPropertyStoreForWindow`, `SHGetSpecialFolderLocation`, `SHGetSpecialFolderPathW`, `SHGetStockIconInfo`, `SHOpenFolderAndSelectItems`, `SHParseDisplayName`, `SHQueryUserNotificationState`, `SetCurrentProcessExplicitAppUserModelID`

### `UXTHEME.DLL` (12 symbols, 1 ordinals)
- **Missing ordinals:** `47`
- **Missing named symbols:** `CloseThemeData`, `DrawThemeBackground`, `DrawThemeEdge`, `GetCurrentThemeName`, `GetThemeBackgroundContentRect`, `GetThemeBackgroundRegion`, `GetThemeColor`, `GetThemeMargins`, `GetThemePartSize`, `IsAppThemed`, `IsThemeBackgroundPartiallyTransparent`, `OpenThemeData`

### `DWMAPI.DLL` (10 symbols)
- **Missing named symbols:** `DwmDefWindowProc`, `DwmExtendFrameIntoClientArea`, `DwmFlush`, `DwmGetCompositionTimingInfo`, `DwmGetWindowAttribute`, `DwmInvalidateIconicBitmaps`, `DwmIsCompositionEnabled`, `DwmSetIconicLivePreviewBitmap`, `DwmSetIconicThumbnail`, `DwmSetWindowAttribute`

### `SHLWAPI.DLL` (6 symbols)
- **Missing named symbols:** `AssocQueryStringW`, `PathAppendW`, `PathFindFileNameW`, `PathGetDriveNumberW`, `PathRemoveFileSpecW`, `SHDeleteKeyW`

### `D3D9.DLL` (5 symbols)
- **Missing named symbols:** `D3DPERF_BeginEvent`, `D3DPERF_EndEvent`, `D3DPERF_GetStatus`, `D3DPERF_SetMarker`, `Direct3DCreate9`

### `IPHLPAPI.DLL` (5 symbols)
- **Missing named symbols:** `GetAdaptersAddresses`, `GetIpAddrTable`, `GetIpForwardTable`, `GetIpNetTable`, `NotifyAddrChange`

### `SETUPAPI.DLL` (5 symbols)
- **Missing named symbols:** `CM_Get_Device_IDW`, `SetupDiDestroyDeviceInfoList`, `SetupDiEnumDeviceInfo`, `SetupDiGetClassDevsW`, `SetupDiGetDeviceRegistryPropertyW`

### `USP10.DLL` (5 symbols)
- **Missing named symbols:** `ScriptBreak`, `ScriptFreeCache`, `ScriptGetCMap`, `ScriptItemize`, `ScriptShape`

### `CRYPT32.DLL` (3 symbols)
- **Missing named symbols:** `CertFindCertificateInStore`, `CertFreeCertificateChain`, `CertGetCertificateChain`

### `VERSION.DLL` (3 symbols)
- **Missing named symbols:** `GetFileVersionInfoSizeW`, `GetFileVersionInfoW`, `VerQueryValueW`

### `WS2_32.DLL` (3 symbols)
- **Missing named symbols:** `WSAIoctl`, `getnameinfo`, `inet_ntop`

### `USERENV.DLL` (2 symbols)
- **Missing named symbols:** `CreateEnvironmentBlock`, `DestroyEnvironmentBlock`

### `WINTRUST.DLL` (2 symbols)
- **Missing named symbols:** `WTHelperProvDataFromStateData`, `WinVerifyTrust`

### `WTSAPI32.DLL` (2 symbols)
- **Missing named symbols:** `WTSRegisterSessionNotification`, `WTSUnRegisterSessionNotification`

### `COMCTL32.DLL` (1 symbols)
- **Missing named symbols:** `InitCommonControlsEx`

### `MSIMG32.DLL` (1 symbols)
- **Missing named symbols:** `GradientFill`

### `RPCRT4.DLL` (1 symbols)
- **Missing named symbols:** `UuidCreate`

### `WSOCK32.DLL` (0 symbols, 30 ordinals)
- **Missing ordinals:** `1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 51, 52, 53, 54, 57, 111, 115, 116, 151`

### `OLEAUT32.DLL` (0 symbols, 3 ordinals)
- **Missing ordinals:** `6, 8, 9`

