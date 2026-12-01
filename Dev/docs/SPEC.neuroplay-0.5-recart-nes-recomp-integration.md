# Integration Specification Report: `reCart` (`v0.7.0`) & `MetalGearRecomp` — NeuroPlay `v0.5.0` Adapter Readiness

- **Report ID / Filename:** `0.1.0.2026-11-21_0518.-.neuroplay-0.5-recart-nes-recomp-integration.md`
- **Target Project:** `reCart` (`D:\Projects\Personal\reCartOne\`)
- **Detected in Build Version:** `v0.1.0` (`active.state` `version: "0.1.0"`, `activeMilestone: "0.2.0"`)
- **Created / Detected At (`createdAtUtc`):** `2026-11-21T10:18:00.000Z`
- **Locked / Planned At (`lockedAtUtc`):** `Pending — Unplanned`
- **Implemented / Verified At (`implementedAtUtc`):** `Pending`
- **Author:** `@tessa` (synthesizing `@dean`, `@pland`, & `@inspecter` cross-project audit)
- **Severity:** `P2 Moderate` *(Downstream Integration Readiness for `reCart v0.7.0` & `MetalGearRecomp`)*
- **Status:** `Open — Scheduled for v0.3.0 / v0.7.0 (Tracked in 0.3.0 Draft Plan, INTERFACES.md, tasklist.md & task_graph.json)`
- **Linked Implementation Plan:** `Dev\docs\plans\0.3.0.2026-11-27.md` *(Targets `reCart v0.3.0` Audio & `v0.7.0` Runtime API)*

---

## 1. Executive Summary

**NeuroPlay (`v0.5.0`)** adds `ReEngineRuntimeAdapter` to train and play our own static recompilation projects — including `reCart` (`platformId: "nes"`) and `MetalGearRecomp` (`v0.1.0`) — strictly via rendered frames and PCM audio (zero RAM reads). Because `reCart` is currently at `v0.1.0` (`HostSessionRunner(1280, 720)`), and its `Opt-In Runtime API` + `Raw-Media Tier 3 JIT Boot` land in **`v0.7.0`**, NeuroPlay `v0.5.0` will support Track A (`WGC` + per-PID `WASAPI` + `ViGEmBus`/Win32 + `--dump-screenshot`/`--dump-audio` smoke probes) on current builds and Track B (`NPSB v1` / `sensoryOnlyBot` over `reEngine v0.11.0+` + `reCart v0.7.0+`) once available.

---

## 2. Engine-Specific Findings & Readiness Requirements

1. **Canonical `platformId` & `HybridActionSpec` Alignment:**
   - `reCart` maps strictly to canonical `platformId = "nes"` (`EngineAliasCatalog`: `reCart` <-> `reCartOne` <-> `reNes`).
   - Expose NES `8`-button `gamepadButtonsMask` (`Up`, `Down`, `Left`, `Right`, `A`, `B`, `Start`, `Select`) cleanly through `reEngine.Host` `InjectBotFrame` without requiring OS window focus, and map quick-save/load (`RCARTQS2` in `v0.2.0`) through `POST /api/runtime/v1/sensory/state` (`saveSlotIndex`, `action: "save"|"load"|"reset"`).
2. **Pre-Decimation `v0.3.0` Blip-Buffer PCM Tap & Raw-Media Boot:**
   - Ensure `v0.3.0` `BlipBufferDsp` + `reCart` `v0.7.0` forward pre-mute, un-decimated PCM audio frames cleanly to `reEngine.Host`'s `NPSB v1` stream (`48,000 Hz` or normalized rate metadata in `NPSB v1` header) even under `fastForwardMultiplier` (`2.0..4.0+`) or `shouldMuteOnFocusLoss`.
   - When `v0.7.0` enables **Standalone Raw-Media Tier 3 JIT Boot** (`.nes` / `.fds` without `.recomp`), honor `--rom <path>` + `--runtime-api-port` + `sensoryOnlyBot` scope so NeuroPlay can test arbitrary NES dumps cleanly inside `reCart` while keeping `staticAotOnly` and `interpreterOracle` boundaries intact.
3. **Zero-RAM-Read Enforcement (`R12 sensoryOnlyBot`):**
   - When `reCart v0.7.0` wires `ICartResearchInspector` (6502/PRG profiler, PPU nametable/CHR/OAM inspector, APU solo), ensure the `sensoryOnlyBot` token returns **`403 Forbidden`** on every research/RAM/PPU-internal route and strictly keeps `F3` / Research Rail UI hidden when `isCleanCaptureModeEnabled == true`.
4. **Canonical Overscan Geometry:**
   - Expose consistent `256x240` canonical frames (`CleanNative`) so `MetalGearRecomp` / `reCart` observations match NeuroPlay's `platforms/nes/` visual backbone.
