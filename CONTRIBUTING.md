# Contributing to 灵言 · Lingora

Thank you for helping improve **灵言 · Lingora**!

## Development Setup

```powershell
git clone https://github.com/asd550511919-gif/lingora.git
cd lingora
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts/download_models.py --vad-only   # or omit --vad-only to include ERes2NetV2 voiceprint model
```

Copy `.env.example` to `.env` (or configure directly in the UI) with your own OpenAI-compatible gateway and ASR interface.

## Module Architecture

| Module | Responsibility |
| :--- | :--- |
| `lingora.py` | Clean top-level launcher |
| `lingora_ui.py` | HiDPI dark settings panel, minimize-to-tray lifecycle, DPAPI key management |
| `lingora_island.py` | Native Win32 `UpdateLayeredWindow` per-pixel alpha AI Dynamic Island & System Tray |
| `lingora_bridge.py` | Local HTTP/WebSocket bridge, gateway router, SSE normalizer, circuit breaker |
| `lingora_asr.py` | Pluggable zero-secret ASR client (OpenAI-compatible HTTP + custom WebSocket) |
| `lingora_audio.py` | Streaming neural `FireRedVAD`, 260ms speculative EOU, `ERes2NetV2` voiceprint, Windows SAPI TTS |
| `lingora_fastlane.py` | 1ms deterministic OS/browser fast-lane, Read-Only hard lock, per-app scoped notes |
| `lingora_win32.py` | DPAPI, Win32 `JobObject`, UWP `CoreWindow` penetration, 50ms single-point UIA guard, `TimelineLedger` |

## Checks Before Opening a PR

```powershell
python -m py_compile lingora.py lingora_asr.py lingora_audio.py lingora_bridge.py lingora_fastlane.py lingora_island.py lingora_ui.py lingora_win32.py scripts/download_models.py
python -m unittest discover -s tests -v
```

Please make sure your PR contains **zero API keys, private IPs, personal paths, or logs**.
