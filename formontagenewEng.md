# iw3x.dll — montage guide (current version v39)

Quick reference for the mirror features of `iw3x.dll` for recording and editing frag movies in CoD4 1.7 MP. Covers all current dvars (v33 depth-fix, v35 HUD-mirror, **v36 r_fullMirrorDepth**, **v37.2 filmtweak-aware tonemap detect**, **v38.2 r_blur ghost fix**, **v39 map-permutation fix + once-per-frame latch**) and recommended presets.

---

## 1. What is `iw3x.dll`

A third-party client DLL for CoD4 1.7 MP (`iw3mp.exe`). Loaded via a loader (`iw3xo-mp.exe` / `iw3xo.exe`), it hooks D3D9 and selected engine functions. **No game files are modified** — everything works through runtime hooks and is toggled with dvars on the fly.

Architecturally the DLL = a **proxy `d3d9.dll`** + hooks on individual engine functions. It loads in place of the system `d3d9.dll` and intercepts `IDirect3DDevice9` methods (DrawPrimitive, EndScene, SetPixelShaderConstantF, etc.) — which is what makes it possible to detect the tonemap pass, HUD pass, and gun pass via shader-constant signatures and alter rendering on the fly.

### What it can do (important for montage)

- **Mirror viewmodel** — weapon in the left hand, via render-to-texture (no inverted normals or cull, the gun looks correct).
- **Mirror FX** — brass, muzzleflash, tracers are mirrored along with the weapon.
- **r_fullMirror 1/2** — full flip of the entire frame (world + gun, or world + gun + HUD).
- **r_hudMirror (v35)** — separate HUD mirroring for combining with ReShade Flip.fx.
- **r_fullMirrorDepth (v36)** — flips the main depth-stencil after r_fullMirror so ReShade MXAO/SSAO doesn't draw ghost gun shadows on walls.
- **r_mirrorViewmodel_depthFix (v33)** — targeted depth-fix for the gun (also about MXAO).
- **filmtweak-aware tonemap detect (v37.2, transparent)** — the gun follows `r_filmTweakBrightness/Contrast/Desaturation`, `r_contrast`, `r_desaturation` at any values. No dvar — works automatically.
- **r_blur ghost fix (v38.2, transparent)** — the BB flip and HUD capture now fire AFTER the engine's blur composite, not in the middle of it. Previously `r_blur 1` + `r_fullMirror 1` (or `r_hudMirror 1`) produced a "ghost" on top of the flip. No dvar — works automatically.
- **map-permutation fix (v39, transparent)** — `r_fullMirror 1` now works reliably on the first attempt on maps that select an alternate tonemap-shader permutation (e.g. citystreets). Previously world mirroring on such maps was a "restart lottery". No dvar — works automatically.
- Other (for reference): map exporting, day/night cycle, RTX Remix support, custom movement, devgui (`/devgui`).

Details and upstream release builds: https://github.com/xoxor4d/iw3xo-dev (this fork = upstream + patches v32–v39).

---

## 2. TL;DR — montage presets

### A. Left-handed gameplay (without the "flipped camera" effect)
```
/r_mirrorViewmodel_rtt 1
/r_mirrorViewmodel_mirrorFx 1
/r_mirrorViewmodel_mirrorFxAxis 2
```
Weapon, hands, brass, muzzleflash, tracers — all on the left side. World and HUD stay normal.

### B. "Flipped camera" + readable HUD (recommended for edits)
```
/r_mirrorViewmodel_rtt 1
/r_mirrorViewmodel_mirrorFx 1
/r_mirrorViewmodel_mirrorFxAxis 2
/r_fullMirror 1
/r_fullMirrorDepth 1            // default; enables the ghost-MXAO fix
```
World and FX are mirrored, the weapon ends up visually on the **right** thanks to the double flip, and the HUD stays in normal orientation. Perfect for the "recorded normally, edited mirrored" effect without losing UI readability.

> With ReShade MXAO/SSAO/RTGI you **must** keep `r_fullMirrorDepth 1` (the default), otherwise ghost shadows of the gun and geometry will float on walls in mirror-wrong positions. Without ReShade `r_fullMirrorDepth` silently no-ops — always safe to leave at 1.

### C. Mirrored world + readable HUD via ReShade Flip.fx
```
/r_mirrorViewmodel_rtt 1
/r_mirrorViewmodel_mirrorFx 1
/r_mirrorViewmodel_mirrorFxAxis 2
/r_hudMirror 1
```
Used together with ReShade `Flip.fx`: ReShade mirrors the whole final frame while `r_hudMirror 1` pre-mirrors the HUD inside the engine → on screen the HUD reads normally, world + gun are mirrored. See section 6 (known limitation with the killstreak banner).

### D. Brute-force — flip the whole frame including the HUD
```
/r_fullMirror 2
/r_fullMirrorDepth 1            // default
```
One horizontal flip of the whole back buffer in EndScene. The simplest option. Downside — HUD digits will be mirrored.

### E. With motion-blur (v38.2)
Any of presets A–D **+** enable blur:
```
/r_blur 1                       // or higher — e.g. 2/3
```
In v38.2 the ghost strip with `r_blur 1` + `r_fullMirror 1` / `r_hudMirror 1` is gone — the flip and HUD capture now fire **after** the engine's blur composite. No extra dvars needed.

### F. Cinematic filmtweak / contrast / desaturation (v37.2)
Any of presets A–D **+** tune the curve:
```
/r_filmTweakEnable 1
/r_filmTweakBrightness 0.05
/r_filmTweakContrast 1.2
/r_filmTweakDesaturation 0.15
// or (old style)
/r_contrast 1.2
/r_desaturation 0.15
```
In v37.2 the PSCF c7 fingerprint was widened + an RGB-gated PS-pointer cache was added → the tonemap pass is detected at any filmtweak values, and the gun (via `rttTonemapInject 1` default) goes through the same tonemap curve as the world. v39 added a second signature variant — filmtweaks can be changed freely on any map, including citystreets. No dvars from our DLL are needed for this.

### G. Turn everything off
```
/r_fullMirror 0
/r_fullMirrorDepth 0
/r_hudMirror 0
/r_mirrorViewmodel_rtt 0
/r_mirrorViewmodel_mirrorFx 0
```

---

## 3. Full list of mirror commands

### 3.1 Core pipeline (mirror viewmodel)

| dvar | range / default | purpose |
|------|---|---|
| `r_mirrorViewmodel_rtt` | 0/1, default 0 | **Master switch.** Renders the gun into an off-screen RT, composites it back with a UV flip. Correct normals/cull. |
| `r_mirrorViewmodel_rttTonemapInject` | 0/1, default **1** | Injects the mirrored gun into the tonemap source before the final tonemap pass → correct lighting / no "sandy" tint / follows filmtweak. Keep at 1. |
| `r_mirrorViewmodel_rttEarlyComposite` | 0/1/2, default **1** | When to composite: 0=at EndScene (gun covers HUD), 1=pre-HUD (HUD draws over the gun; default), 2=both (diagnostics). |
| `r_mirrorViewmodel_compositeSrgb` | 0..3, default **1** | sRGB flags during composite. 1 = linear sample → sRGB write (normal). Only change if you see color artifacts. |
| `r_mirrorViewmodel_rttBlend` | 0..3, default **2** | Blend for the composite. 2 = ONE/ONE additive (default). 1/3 = with alpha-test, if the shader writes alpha=0. |
| `r_mirrorViewmodel_depthFix` | 0..3, default **2** | v33: fixes ReShade MXAO bleed-through **on the gun**. 2 = single stamp pass (default). 0 = off if you don't use depth-reading post-fx. |
| `r_mirrorViewmodel_clearRttDepth` | 0/1, default **1** | v33: clears the off-screen depth at end of frame so ReShade Generic Depth can't pick it up and draw phantom AO at the gun's original right-side position. |

### 3.2 FX mirror (brass / muzzleflash / tracers)

| dvar | range / default | purpose |
|------|---|---|
| `r_mirrorViewmodel_mirrorFx` | 0/1, default 0 | FX-mirror switch. Mirrors first-person FX within `mirrorFxDist` of the camera. World FX are untouched. |
| `r_mirrorViewmodel_mirrorFxAxis` | 0/1/**2** | How to mirror tag orientation (determines brass eject direction). **2** = right-handed mirror (recommended). 0 = origin only (brass drifts while turning). 1 = full mirror (left-handed, can crash `AxisToAngles`, do not use). |
| `r_mirrorViewmodel_mirrorFxDist` | float, default 64.0 | Radius (in units) within which FX counts as first-person. 64 catches muzzleflash/brass on viewmodel tags. |
| `r_mirrorViewmodel_mirrorFxAxisIdx` | 0/1/2, default **1** | Which `viewaxis` axis is the reflection-plane normal. 1 = right (correct). Don't touch. |
| `r_mirrorViewmodel_mirrorFxLog` | int, default 0 | Log the next N FX mirror events to the console (debugging). |

### 3.3 Full-frame mirror

| dvar | range / default | purpose |
|------|---|---|
| `r_fullMirror` | 0/1/2, default 0 | **Fullscreen mirror.** 1 = flip before the HUD (world+gun mirrored, HUD normal; paired with `r_mirrorViewmodel_rtt 1` the gun ends up visually on the right). 2 = flip in EndScene (everything including HUD). **v39:** mode 1 works reliably on the first attempt on all maps (see §5). |
| `r_fullMirrorDepth` | 0/1, default **1** | **v36.** Additional flip of the main depth-stencil after each `r_fullMirror` color flip. Without it ReShade MXAO/SSAO computes occlusion on the original (unflipped) geometry and overlays it on the flipped color → "ghost" gun and geometry shadows appear on walls in mirror-wrong positions. With it AO lands correctly. No-op without ReShade — always safe to keep at `1`. |
| `r_hudMirror` | 0/1, default 0 | **v35.** Separate HUD mirror via capture into a HUD-RTT + composite with UV flip. Designed to pair with ReShade `Flip.fx`. Doesn't touch world/gun/post-FX. See section 6 (known limitation). |

### 3.4 Engine commands relevant to montage (not from our DLL, but used together)

| dvar / cmd | note |
|------|---|
| `r_blur` | motion-blur. **v38.2 compatible** with `r_fullMirror 1` and `r_hudMirror 1` — the ghost strip is gone. |
| `r_filmTweakEnable` / `r_filmTweakBrightness` / `r_filmTweakContrast` / `r_filmTweakDesaturation` / `r_filmTweakInvert` / `r_filmTweakDarkTint` / `r_filmTweakLightTint` | cinematic post-FX curve. **v37.2/v39 compatible** with `r_mirrorViewmodel_rtt 1` and `r_fullMirror 1` — the gun goes through the same curve, no "sandy" tint at any values on any map. |
| `r_contrast` / `r_desaturation` | legacy contrast/desaturation. Same — covered by v37.2/v39. |
| `r_dof_enable` / `r_dof_tweak` | depth-of-field. **NOT compatible** with `r_mirrorViewmodel_rtt 1` — the gun disappears (see section 6). Keep at **0**. |

### 3.5 Legacy matrix-flip path (do not use)

Before RTT there was a matrix-flip path that flipped the sign of a projection-matrix column. It produced left-handed geometry and broke normals. Kept only for debugging. **Do not use with `r_mirrorViewmodel_rtt 1` enabled.**

| dvar | purpose |
|------|---|
| `r_mirrorViewmodel_method` | Matrix-flip pattern (0..7). |
| `r_mirrorViewmodel_flipVSCF` | Trigger the flip on a VSCF upload. |
| `r_mirrorViewmodel_flipFollow` | How many subsequent matrix uploads to flip as well. |
| `r_mirrorViewmodel_flipAxis` | Which 4-float group is flipped (0..9). |
| `r_mirrorViewmodel_flipReg` | Which shader register is the start (0/4/24). |
| `r_mirrorViewmodel_cullFix` | Compensation for the inverted cull mode. |

### 3.6 Diagnostics / service

| command / dvar | purpose |
|------|---|
| `r_mirrorViewmodel_log` | 0=off, 1=per-scene, 2=verbose. Enable if something breaks. |
| `/mirror_dump <frames>` | Captures N frames (1..120, default 3) into `main/mirror_dump_<timestamp>.txt`. Handy bind: `/bind F10 "mirror_dump 3"`. |
| `/mirror_func_bytes <hex_addr> [count]` | Prints the first N (default 32) bytes at an address — for hook debugging. Example: `/mirror_func_bytes 0x433F00 32`. |
| `[fmlog]` (v39, diagnostics) | With `r_mirrorViewmodel_log 1` (or 2) and `r_fullMirror` enabled, every frame prints `[fmlog] f=N FM SUMMARY mode=.. c7=.. struct=.. flips=..` to the console. A healthy mirrored frame: `c7=1 flips=1`. `c7=0 flips=0` = fingerprint detection didn't fire (an unknown tonemap-shader permutation). At log=2 each c7 match is additionally logged with its values. The same counters appear in `/mirror_dump` (the `FM:` line). |

---

## 4. Montage workflow

### 4.1 Left-handed gameplay (no full-mirror)
1. Enable preset A (see §2).
2. Record the demo as usual — weapon, brass, flash, tracers on the left side.
3. Demos play back identically with any set of mirror dvars: you can record without mirror and play back with mirror.

### 4.2 "Flipped camera" effect with a readable HUD
1. Play back the demo.
2. Enable preset B (see §2).
3. On the recording the world will be mirrored, the weapon on the right (double flip), the HUD readable.
4. If you use ReShade with MXAO/SSAO — `r_fullMirrorDepth 1` (default) is mandatory: otherwise ghost shadows will float on walls.
5. Also recommended: `r_mirrorViewmodel_depthFix 2` (default) and `r_mirrorViewmodel_clearRttDepth 1` (default) — the v33 fix pair that removes phantom AO on the gun independently of v36.
6. **v39:** it's now safe to put `r_fullMirror 1` directly in your startup cfg — mirroring works on the first attempt on any map (previously citystreets required restarts).

### 4.3 Pairing with ReShade Flip.fx
1. Enable `Flip.fx` in the ReShade overlay.
2. In-game — preset C (see §2). The HUD is pre-mirrored in the engine, ReShade flips everything → HUD normal, world+gun mirrored.
3. Alternative without ReShade: preset D (`r_fullMirror 2` + `r_fullMirrorDepth 1`) — but the HUD will be mirrored.

### 4.4 Cinematic look (filmtweak, motion-blur)
1. Enable any mirror preset (A/B/C/D).
2. Add preset F (filmtweak) and/or preset E (r_blur). They're independent — can be combined.
3. No extra dvars from our DLL are needed. v37.2, v38.2 and v39 are transparent fixes.

### 4.5 Screenshots
The game's `/screenshot` command captures the final back buffer, so it works correctly with all mirror modes (what you see is what gets saved).

---

## 5. How it works (simplified)

**Mirror viewmodel (`r_mirrorViewmodel_rtt 1`).** The gun is detected by the `depthHackNearClip` projection-matrix signature → the RT is switched to an off-screen color+depth → the gun is drawn there → on the final tonemap pass (PSCF c7 fingerprint) the RT is composited into the tonemap source with horizontally flipped UVs → the tonemap pass writes everything to the BB. Geometry is untouched, normals/cull stay correct.

**FX mirror (`r_mirrorViewmodel_mirrorFx 1`).** Hook on `CG_DObjGetWorldBoneMatrix` (address `0x433F00`, 8-byte trampoline, v29). After the engine reads the tag position, we mirror `origin` through the camera plane with normal = `viewaxis[1]` (right), and `axis` depending on mode (the RH mirror in mode 2 keeps det=+1, brass eject mirrors correctly).

**`r_fullMirror`.** On the PSCF c7 signature it sets `g_pending_fullmirror_flip` → after the next draw (= tonemap output) `StretchRect(BB → flip_tex)` + draw a fullscreen quad with UV(1→0) back onto the BB. Mode 1 = before the HUD, mode 2 = in EndScene.

**`r_fullMirrorDepth` (v36).** After each `do_fullscreen_flip` it runs a 2-pass pixel-shader pipeline that flips the main depth-stencil:
- Pass 1: reads the main DSV (as an INTZ texture) with mirrored UVs → writes into a scratch INTZ surface.
- Pass 2: reads the scratch INTZ with straight UVs → writes back into the main DSV.

The pixel shader is assembled at runtime via `D3DXAssembleShader`:
```
ps_2_0
dcl_2d s0
dcl t0.xy
texld r0, t0, s0
mov oC0, r0           ; color masked out via COLORWRITE=0
mov oDepth, r0.x      ; main payload — copy of the depth value
```
ReShade's EndScene/Present hook fires after our EndScene → MXAO sees the already-flipped depth and computes occlusion in coordinates matching the visible (flipped) color. No-op safety: if the main DSV isn't INTZ format (= ReShade Generic Depth not active), the function silently returns false and the depth is untouched.

**`r_hudMirror` (v35).** On the same PSCF c7 → `begin_capture` switches the RT to a HUD-RTT (separate off-screen color, no DSV). All HUD draws write into the HUD-RTT. In EndScene `composite()` blits the HUD-RTT back onto the BB with a horizontal UV flip.

**`r_mirrorViewmodel_depthFix 2` (v33).** A targeted stamp into the main DSV: after the gun composite it draws a quad at the mirrored gun's pixel positions (with UV flip from the RTT mask) and writes `oDepth = 0` (near-Z). MXAO sees "there's an occluder here" and stops shining through the gun with a wall shadow. Complements v36 for the `r_mirrorViewmodel_rtt=1` without `r_fullMirror` case.

**`r_mirrorViewmodel_clearRttDepth 1` (v33).** In EndScene does a `Clear(D3DCLEAR_ZBUFFER)` on the off-screen RTT depth. ReShade Generic Depth scans all depth-stencil surfaces and may automatically pick our RTT depth (which contains the ORIGINAL unflipped gun) instead of the main DSV → phantom AO at the original right-side position. Clearing makes that pick harmless.

**Filmtweak detect (v37.2, transparent).** The engine's tonemap pass is detected by a PSCF c7 fingerprint (an array of 4 floats). At default filmtweaks the pattern is `(R,G,B,1.0)` or `(-α,-α,-α,β)`. With non-default filmtweaks (`r_filmTweakBrightness/Contrast/Desaturation`, `r_contrast`, `r_desaturation`) c7 changes shape. v37 widened the fingerprint into a structural test (`c70==c71==c72` + `-1.5 < c70 < 0` + `0.5 < c73 < 20`). v37.1 dropped the PS-pointer cache (it caused a ghost at default values). v37.2 brought the cache back but enables its fallback only when `R==G==B` — separating the tonemap PS from post-FX PSes (whose RGB differ). No new dvar — the fix works automatically.

**r_blur ghost fix (v38.2, transparent).** Engine `r_blur` accumulates frame history into 320×180 downsample RTs and composites onto the BB **after** our `do_fullscreen_flip` → a "ghost" of the unflipped world over the flipped BB. v38 tried triggering the flip on `D3DRS_ALPHATESTENABLE=TRUE` — but blur itself toggles ATE→1→0, so the flip fired inside the blur, before the composite → the ghost remained. v38.2 found a unique HUD-start signal as a 4-state sequence `CULLMODE=1 → ALPHABLENDENABLE=1 → SRCBLEND=2 → ALPHATESTENABLE=1 (rising 0→1)`. This signature is present both at `r_blur=0` and `r_blur=1`, but **never** occurs on the blur composite's ATE risings. `hud_start_detect::observe()` is a shadow-state detector returning `true` once per frame on this signature. It's used both for the deferred `r_fullMirror` flip (when `r_blur > 0`) and for the HUD-RTT capture (`r_hudMirror 1`). If no HUD-start arrives in a frame (menu/console) — an EndScene fallback flips at the end.

**Map-permutation fix (v39, transparent).** On some maps (e.g. citystreets) the engine selects a different tonemap-shader permutation that uploads `c7 = (k, k, k, 4095.0)` — where `k` is a small filmtweak-derived value of **either sign**. The old structural signature (`c70 < 0`, `c73 < 20`) never matched it, so detection only worked if the PS-pointer cache (v37.2) had already been latched by a structural match somewhere else (menu / another map / other filmtweaks) — hence the "restart lottery": launching the game straight onto such a map → empty cache → the world doesn't mirror until a restart. v39 added a second structural signature variant: equal RGB + `|c70| < 1.5` + `c73 ≈ 4095`. Second part of the fix: this permutation uploads its c7 **twice per frame** — each match would schedule a pending flip, and two flips cancel each other out (color and depth return to the original orientation → the world looks unmirrored). A once-per-frame latch (`g_fullmirror_flip_done_this_frame`) was added: after the frame's first successful flip the detector refuses to arm again. No new dvar — works automatically.

---

## 6. Known limitations

- **`r_dof_tweak 1` / `r_dof_enable 1` (in ADS) — the weapon disappears with `r_mirrorViewmodel_rtt 1`.** Engine DOF is a post-FX between tonemap and HUD; it reads the main DSV for distance-to-focus. The v33 depth-fix writes `z=0` on gun pixels (needed for MXAO/SSAO), DOF interprets this as "very far from focus" and blurs the gun pixels with neighboring wall pixels into invisibility. The `r_mirrorViewmodel_dofWorkaround` (deferred composite after DOF) was rejected as it broke the gun's color/mirroring. **Recommendation:** keep `r_dof_enable 0` and `r_dof_tweak 0` for recording/editing. If you really need DOF in a shot — add it in post (Sapphire Defocus Prism / OpticalFlares Bokeh / Resolve Lens Blur, etc.).
- **`r_hudMirror 1` — bold outline on the killstreak banner and world-space nicknames.** Known limitation of the current build. The outline shader of these elements uses `SEPARATEALPHABLENDENABLE` with `srca=INVDESTALPHA, dsta=ZERO` — when rendering into the HUD-RTT the alpha channel is computed differently, which visually thickens the outline. All 4 tested hypotheses (alpha squaring v35.16, SetRenderState override v35.19, per-draw force v35.20, stencil masking v35.21) were disproven by diagnostics; a working fix requires invasive shader-resource inspection with regression risk and was deferred. The rest of the HUD mirrors correctly. **Recommendation:** for edits where killstreak banners are visible — use preset D (`r_fullMirror 2`) or preset B without `r_hudMirror`.
- **Phase 1 (v35.15) fixed.** Previously with `r_hudMirror=1` the world flipped for ~42 frames during damage-flash/death-cam. Now the post-FX fullscreen quad is detected by a large RT texture on stage 0 and redirected straight to the back buffer, bypassing the HUD-RTT.
- **`mirrorFxAxis 1` crashes on firing** — kept for documentation only, do not use.
- **Only first-person FX are mirrored.** Brass/flashes from other players in the world are not mirrored (and shouldn't be).
- **Demos recorded BEFORE enabling mirror** play back correctly — mirror works on the render side.
- **On some maps with exotic post-FX** the PSCF c7 fingerprint can disappear → `r_mirrorViewmodel_rttEarlyComposite` falls back to the EndScene composite (HUD will be under the gun). The main known case (the citystreets permutation `c7=(k,k,k,4095)`) is fixed in v39; if yet another permutation shows up — see the `[fmlog]` diagnostics in §3.6.
- **`r_fullMirrorDepth` depends on ReShade Generic Depth.** If ReShade is off / Generic Depth inactive / the driver doesn't support FOURCC INTZ — the function silently no-ops. I.e. the fix only kicks in when it's actually needed (for MXAO/SSAO/RTGI). Nothing breaks without ReShade.

---

## 7. Mirror-feature patch history

| ver | what was added |
|-----|---|
| v15 | basic RTT mirror viewmodel |
| v20 | early composite via PSCF c7 fingerprint (HUD above the gun) |
| v23 | generalized PSCF fingerprint (live game + demo replay) |
| v24 | sRGB write-encode (fix for the "sandy" tint) |
| v25 | tonemap-source injection (correct lighting) |
| v26 | `CG_DObjGetWorldBoneMatrix` hook for FX mirror |
| v29 | 8-byte trampoline (fix for the crash on firing) |
| v31 | RH-mirror axis mode 2 (fix for brass drift while turning) |
| v32 | `r_fullMirror` for full-frame flip |
| v33 | `r_mirrorViewmodel_depthFix`, `r_mirrorViewmodel_clearRttDepth` (ReShade MXAO/SSAO fixes **on the gun**) |
| v34 | first version of `r_hudMirror` (matrix-flip; removed as unclean) |
| v35.x | `r_hudMirror` via HUD-RTT capture + composite (current implementation) |
| v35.15 | Fix for damage/death world-flip: post-FX fullscreen quad escape to BB via large RT texture |
| v35.22 | Cleanup — diagnostics removed, only working v35.15 + basic counters kept. Phase 2 (bold outline) accepted as known limitation. |
| v36 | `r_fullMirrorDepth` — main DSV flip after `r_fullMirror`, fixes ghost MXAO/SSAO **on the mirrored world** via 2-pass ps_2_0 pipeline + scratch INTZ. No-op without ReShade Generic Depth. |
| v37 | Widened PSCF c7 fingerprint — gun follows filmtweak. Caused a ghost at default values. |
| v37.1 | Dropped the PS-pointer cache (source of the v37 ghost). Gun stopped following filmtweak again. |
| **v37.2** | PS-pointer cache returned with an RGB-equality gate (`R==G==B`): the cache fallback fires only for the tonemap PS (whose RGB are equal), not for post-FX PSes. Gun follows filmtweak / contrast / desaturation at any values. |
| v38 | Attempt to defer the flip after the blur composite via an `ALPHATESTENABLE=TRUE` trigger. Didn't work — blur toggles ATE itself. |
| v38.1 | Extended SRS log to find a unique HUD-start signal (`r_mirrorViewmodel_logBlur`, diagnostics, removed in the final). |
| **v38.2** | HUD-start signature `CULLMODE=1 + ABE=1 + SB=2 + ATE 0→1`. The deferred `r_fullMirror` flip and `r_hudMirror` capture now fire **after** the blur composite. Ghost eliminated in both scenarios. |
| **v39** | Fix for "citystreets doesn't mirror on the first attempt": (1) second tonemap-signature variant `c7=(k,k,k,4095)` (on citystreets the old structural match never passed and detection only worked via a randomly-latched PS cache — the "restart lottery"); (2) once-per-frame flip latch — citystreets emits this c7 twice per frame, two flips would cancel each other out. Plus `[fmlog]` diagnostics (see §3.6). |

---

## 8. Other useful DLL commands (not mirror, but handy)

| command | purpose |
|---|---|
| `/devgui` | dev GUI (RTX, engine, etc.). Suggested bind: `/bind F5 devgui`. |
| `/condump` | saves the console contents into `root/iw3xo/condump/`. |
| `/help` | opens https://xoxor4d.github.io/projects/iw3xo/#in-depth |
| `/iw3xo_github` | opens the upstream repository. |
| `/menu_open <name>` | open a menu by name. |
| `/dump_modes` | (RTX) dump modes. |
| `/dumpreflections` | dump the current map's reflection probe textures into `root/iw3xo/reflection_cubes/`. |
| `/mapexport`, `/mapexport_selectionAdd`, `/mapexport_selectionClear` | export map collision into Radiant format. |
| `/menu_export <name> [subdir]`, `/menu_export_itemdefs <name> [subdir]`, `/menu_list` | export UI menus into `root/menu_export/`. |
| `/radiant_saveSelection`, `/radiant_clearSaved` | live-link with the Radiant editor. |
| `/pm_preset_stock`, `/pm_preset_q3`, `/pm_preset_cs` | movement presets (stock CoD4 / Quake3 / Counter-Strike). |
| `/rtx_rebuild_world`, `/rtx_rebuild_all` | (RTX) rebuild fixed-function vertex buffers. |
| `/mapsettings_update`, `/mapsettings_get_defaults` | (RTX) reload `map_settings.ini` / get defaults. |
| `/mainmenu_reload`, `/mainmenu_reload_changelog` | reload the main menu zone. |

---

## 9. If something breaks — troubleshooting

1. **Gun invisible / black** — check `r_mirrorViewmodel_rttBlend` (try 1 or 3 = with alpha-test). If `r_dof_tweak` or `r_dof_enable` (in ADS) is on — turn them off, see section 6.
2. **Gun with a "sandy" tint** — `r_mirrorViewmodel_rttTonemapInject 1` and `r_mirrorViewmodel_compositeSrgb 1` (default).
3. **Brass flies the wrong way** — `r_mirrorViewmodel_mirrorFxAxis 2` (RH-mirror).
4. **MXAO draws gun shadows on the wall (without `r_fullMirror`)** — `r_mirrorViewmodel_depthFix 2` + `r_mirrorViewmodel_clearRttDepth 1`.
5. **MXAO draws ghost world shadows with `r_fullMirror 1/2`** — `r_fullMirrorDepth 1` (default v36). If that doesn't help — check that ReShade Generic Depth actually picks the right depth (in the ReShade addon UI).
6. **World doesn't mirror with `r_fullMirror 1` on a specific map (e.g. citystreets)** — fixed in v39 (second tonemap-signature variant + once-per-frame latch). If it still reproduces — enable `/r_mirrorViewmodel_log 1` and look at the `[fmlog] ... FM SUMMARY` lines (see §3.6): a healthy frame is `c7=1 flips=1`; `c7=0 flips=0` = detection didn't fire (a new shader permutation). Attach the output + `/mirror_dump 3` to an issue.
7. **Ghost strip with `r_blur 1` + `r_fullMirror 1` or `r_hudMirror 1`** — should work automatically on v38.2. If a ghost is still visible — capture `mirror_dump 3` (see §3.6) on the problem frame and attach it to an issue.
8. **Gun doesn't follow `r_filmTweakBrightness/Contrast/Desaturation` / `r_contrast` / `r_desaturation`** — should work automatically on v37.2 (`r_mirrorViewmodel_rttTonemapInject 1` default). If not — `mirror_dump 3`.
9. **Killstreak banner with a bold outline with `r_hudMirror 1`** — known limitation, switch to `r_fullMirror 2`.
10. **HUD under the gun** — `r_mirrorViewmodel_rttEarlyComposite 1` (default).
11. **Want logs** — `/r_mirrorViewmodel_log 2` for verbose console output, `/mirror_dump 3` for a file dump.

---

*This guide is for the build with patches v32–v39. If you run an older build, the corresponding dvars/fixes won't be there (see §7 for the mapping of what appeared when).*
