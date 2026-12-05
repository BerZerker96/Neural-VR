# Neural VR — legal notes, licences and acknowledgements

This file holds the details the README leaves out.

## Legal notes

Not legal advice. These are the points to know before using or redistributing
Neural Rendering VR.

- **Its own code.** Neural Rendering VR is GPL-3.0-or-later. It contains no
  code from NeuralScreen (PolyForm Strict) and no NVIDIA code. See *Credits*
  for what it learned from other projects and how that was checked.
- **NVIDIA's DLL is not included and must not be redistributed with it.**
  You supply `nvngx_dlssnr.dll` yourself, under the terms you got it with.
- **Two compatibility measures touch how that DLL sees its surroundings:**
  - *Caller name* (always on, required): the DLL serves only callers named
    like NVIDIA's NGX loader (`nvngx.dll`), so Neural Rendering VR reports
    that name for its own module, to that DLL only. CheekyFoveatedDLSS and
    similar tools do the same.
  - *RTX 20/30/40* (opt-in, off by default): see Requirements.

  NVIDIA's RTX SDK licence (section 4) forbids licensees to "bypass, disable,
  or circumvent any technical limitation" of the SDK. If you agreed to that
  licence, or got the DLL under similar terms, these measures may conflict
  with it. That is a contract question between you and NVIDIA. Decide for
  yourself, and keep the RTX 20/30/40 option off if in doubt.
- **Anti-cheat.** Neural Rendering VR works inside VR games. Don't use it in
  online games with anti-cheat. In a game with a known anti-cheat module
  loaded (Easy Anti-Cheat, BattlEye, Vanguard, nProtect GameGuard, XIGNCODE
  and others) the agent never injects and the OpenXR layer stays inactive,
  but the list can't be complete; turn the matching runtime toggle off for
  such games to be sure.
- **Trademarks.** NVIDIA, DLSS and RTX (NVIDIA), SteamVR and OpenVR (Valve),
  Oculus and Meta (Meta), OpenXR and Vulkan (Khronos) are named only to say
  what Neural Rendering VR works with. It is not affiliated with or endorsed
  by any of them.
- **Name change.** Up to 1.7.1 the app was called NeuralVR. Installing 1.8
  removes the old NeuralVR agents, layers and files and keeps your settings.


### The RTX 20/30/40 option

- An NVIDIA RTX GPU (RTX 20, 30, 40 or 50) with a current NVIDIA driver.
  Shipped `nvngx_dlssnr.dll` builds accept only Blackwell (RTX 50); for older
  cards see *Getting the NR model*. **Allow RTX 20/30/40 (unofficial)** in the
  NR model bar is **off by default**. When you turn it
  on, Neural Rendering VR answers that DLL's architecture query with the
  Blackwell value, for that DLL only: only the NR runtime's own NVAPI lookup
  is redirected (its import table), NVAPI itself is not modified, the game's
  own NVAPI queries keep the real answer, and nothing is written to disk.
  

## Licence and acknowledgements

Neural Rendering VR is free software under the **GNU GPL v3.0 or later** (see `LICENSE`).

- **Frame generation:** the *FidelityFX* method follows the approach of AMD's
  FidelityFX frame interpolation and optical flow (method only, own shaders);
  **OFXR-Bridge** by tig3rmast3r (GPL-3.0) and its fork by djules75
  (LGPL-3.0-or-later) inspired universal VR frame generation, and since 4.6.0
  its frame synthesis (`frame_synthesis.hlsl`, `synthesize_midpoint`) and its
  NVIDIA Optical Flow settings are **ported** into Neural Rendering VR's engine
  (its frame synthesis and its FidelityFX / NVIDIA Optical Flow / DLSS Gen methods), with attribution in the
  shader source. Both licences are compatible with the GPL-3.0-or-later; their
  texts are in `third_party/licenses/`. Details in `THIRD_PARTY_NOTICES.md`.

- **[CheekyFoveatedDLSS](https://github.com/ClarkCheekyKent/CheekyFoveatedDLSS)**
  (GPL‑3.0) by ClarkCheekyKent is the reference for the DLSS‑NR feature
  contract: the feature id, the `DLSSNR.*` parameter names, the caller‑identity
  requirement, the LibOVR layer ABI, and the idea of foveating DLSS‑NR in VR.
- **[NeuralScreen](https://github.com/perseval-BLR/NeuralScreen)** by
  perseval‑BLR inspired the idea of running DLSS‑NR on a finished image, and
  its documentation reported that shipped NR runtimes gate on the GPU
  architecture and that extra passes darken the image slightly. NeuralScreen
  is under the PolyForm Strict licence, which does not allow modified or
  derived versions, so Neural Rendering VR uses none of its code. Up to 1.7.0
  (then named NeuralVR), the GPU architecture handling followed NeuralScreen's
  implementation too closely; 1.7.1 replaced it with a new design (an
  import-table filter inside the NR runtime, with the values from NVIDIA's
  public NVAPI reference). Do not redistribute NeuralVR 1.7.0 or older.
  The 1.8.0 sources were compared with NeuralScreen's (12-token sequences of
  code, 9-word sequences of text and comments): the only matches are generic
  Direct3D / Windows API calls, `#include` lists and NVAPI's public struct
  layout.
- Third‑party components: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
