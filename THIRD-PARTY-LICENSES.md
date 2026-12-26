# Third-Party Licenses & Acknowledgements

**灵言 · Lingora** stands on the shoulders of excellent open-source projects. We gratefully acknowledge and credit the following upstream repositories and models:

## 1. Upstream Execution Engine
- **SayHand (`Lenfaa/sayhand`)**
  - Repository: https://github.com/Lenfaa/sayhand
  - License: MIT License (Copyright (c) 2026 Lenfaa)
  - Role: Native Rust Windows desktop execution kernel (`sayhand.exe`) providing DXGI 30fps capture, 14px native coordinate grids, `show_press` red-ring zoom recovery, `look_closer`, Pointer Lease virtual cursor, Direct2D annotations, 5-layer pre-click guard, and `Esc × 2` hardware killswitch.

## 2. Architecture, Audio & Win32 Engineering Reference
- **StarDive (`starixs/StarDive`)**
  - Repository: https://github.com/starixs/StarDive
  - Role: Design and engineering reference for local neural `FireRedVAD` + `ERes2NetV2` personal voiceprint lock, 1ms local deterministic fast-lane, Read-Only hard security lock, per-app scoped notes, 260ms speculative EOU probing, 3-mode acoustic calibration, Windows lock-screen auto-mute, 50ms single-point local UIA high-risk guard, Win32 `JobObject` orphan cleanup, `WDA_EXCLUDEFROMCAPTURE` stealth overlay, UWP `CoreWindow` penetration, and Windows DPAPI local encryption.

## 3. On-Device ONNX Audio Models (Downloaded on Demand via `scripts/download_models.py`)
- **FireRedVAD (Streaming Neural VAD)**
  - Files: `firered_vad.onnx`, `cmvn.json`
  - Source: https://huggingface.co/Mazino0/fire-red-streaming-vad-onnx (FireRedTeam, Apache-2.0)
- **3D-Speaker ERes2NetV2 (`3dspeaker_speech_eres2netv2_sv_zh-cn_16k-common.onnx`)**
  - Source: https://github.com/k2-fsa/sherpa-onnx/releases/tag/speaker-recongition-models (Alibaba DAMO Academy 3D-Speaker / k2-fsa sherpa-onnx, Apache-2.0)

## 4. Python Runtime Dependencies
- `aiohttp` (Apache-2.0), `httpx` (BSD-3-Clause), `numpy` (BSD-3-Clause), `onnxruntime` (MIT), `Pillow` (MIT-CMU), `pywin32` (PSF), `sounddevice` (MIT), `websockets` (BSD-3-Clause).
