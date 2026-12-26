<div align="center">

<img src="assets/lingora_logo.png" width="96" alt="灵言 · Lingora Logo" />

# 灵言 · Lingora

**Windows 全双工语音桌面智能体 · 逐像素透明极光 AI 灵动岛**

*Bring Your Own VLM Gateway & Bring Your Own ASR — Zero Hardcoded Keys, Local-First Privacy.*

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=flat-square&logo=windows)](https://github.com/asd550511919-gif/lingora)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/asd550511919-gif/lingora)
[![License](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](LICENSE)
[![CI](https://github.com/asd550511919-gif/lingora/actions/workflows/ci.yml/badge.svg)](https://github.com/asd550511919-gif/lingora/actions)

</div>

---

**灵言（Lingora）** 是一款专为 Windows 打造的轻量、高安全、零冗余全双工语音桌面智能体。它融合了原生 Rust 桌面控制内核、大厂级逐像素透明极光 **AI 灵动岛**、本地神经网络人声检测与个人声纹锁、**1ms 本地快车道**、**50ms 本地单点 UIA 高危防误触**，并且 **完全开放视觉大模型网关与语音识别（ASR）接口**——你只需填入自己的 API 地址与模型，无任何硬编码密钥或私有服务依赖。

---

## ✨ 效果预览

<div align="center">

**极光 AI 灵动岛（5 种核心状态 · 浅色 / 深色桌面自适应）**

<img src="assets/island_showcase.png" width="540" alt="灵言 AI 灵动岛多状态展示" />

*待命微胶囊 → 360° 极光聆听态 → 流光扫边执行态 → 只读标注安全锁 → 悬停零抢焦操作舱*

<br/>

**深色 HiDPI 设置面板（模型与自定义 ASR 接口 · 语音与安全开关）**

<img src="assets/ui_settings_preview.png" width="760" alt="灵言 Lingora 设置配置面板" />

</div>

---

## 🚀 核心特性

### 1. 大厂级逐像素透明 AI 灵动岛 + 托盘常驻
- 基于 Win32 原生 **`UpdateLayeredWindow`**（32-bit 预乘 BGRA + 1/4 降采样高斯发光，自适应 30fps / 10fps 低功耗呼吸），**零 WebView2 / 零 Tauri 重型内存开销**。
- **临界阻尼弹簧形变**：待命 / 聆听 / 执行 / 1ms 快车道 / 只读锁 / 静音 / 锁屏停麦平滑切换。
- **截屏隐身 + 零焦点劫持**：内置 `WDA_EXCLUDEFROMCAPTURE`（DXGI 截屏对大模型完全不可见）与 `WS_EX_NOACTIVATE`（点击静音/急停/拖动绝不抢焦点）。
- **最小化自动入托盘**：点击 `—` 或 `托盘灵动岛` 后配置面板完全隐藏，**桌面上只保留顶部灵动岛**；再次单击右下角托盘图标即可呼出设置面板（支持 `TaskbarCreated` 崩溃自动恢复）。

### 2. 专业本地音频栈（零隐私上传）
- **FireRedVAD**：本地流式神经网络人声检测（ONNX CPU，~2.4ms/帧）+ **三档声学环境校准**（`安静房间 / 自动自适应 / 嘈杂近场`）与动态底噪追踪。
- **260ms 推测性尾停探针**：停顿 260ms 即抢跑启动决策，未说完继续开口自动无缝续接。
- **ERes2NetV2 个人声纹锁**：8 秒一键录入 192 维中文声纹向量，与语音识别并行校验（~0ms 额外延迟），过滤旁人与背景视频误唤醒。
- **打字静音门（1.35s）** + **Windows 锁屏自动停麦** + **可选 Windows 原生 SAPI TTS 语音回复**。

### 3. 确定性快车道 & 多层本地安全防线
- **1ms 本地快车道**：无歧义高频键鼠与浏览器指令（滚动/续滚、翻页、最大化、回桌面、切窗口、复制/粘贴/撤销、浏览器刷新/标签页/缩放）本地 ~0.5ms 执行、**0 Token 消耗**（严格排除 `撤回` 等歧义词及复合句）。
- **只读硬安全锁**：当说“只看 / 别点 / 框出来 / 标一下 / 在哪里 / 教我怎么”时，在 SSE 协议层物理剥离全部键鼠变更步骤，只允许画框标注与讲解。
- **50ms 本地单点 UIA 高危防误触**：零整树遍历、零 UIA 文本上云。点击/回车/输入前仅探查落点单个控件，命中**密码框、付款、转账、交易委托、永久删除**时自动转为原生 `ask_confirm` 二次确认。
- **按应用作用域轻量备忘**：支持穿透 Windows UWP `CoreWindow` 识别商店应用，仅当对应窗口处于前台焦点时注入一句简短习惯，其他窗口 0 Token 开销。
- **Windows DPAPI 本机加密**：网关 Key、ASR Key 与个人声纹均使用当前 Windows 登录用户的 DPAPI 加密保存（`.gateway_key.dpapi` / `.asr_key.dpapi` / `models/voiceprint.dpapi`），绝不明文落盘。
- **内核 `JobObject` 防孤儿进程 + 端口自动顺延**：退出或异常崩溃时由 Windows 内核自动回收全部托管子进程，并自动规避端口冲突。

### 4. 完全可插拔的视觉网关 & 自定义 ASR 接口
- **视觉/规划模型网关**：兼容任意 OpenAI Responses 协议网关（内置健康目录同步、300s 熔断绕行、红圈放大自动升档路由）。
- **语音识别（ASR）接口**：**零内置密钥**，自由接入任意 OpenAI 兼容 HTTP 转写服务或自定义 WebSocket 流式 ASR 服务。

---

## 🏗️ 架构总览

```mermaid
flowchart LR
    MIC["麦克风 PCM16"] --> VAD["FireRedVAD + 260ms 探针\n+ 打字门/锁屏停麦"]
    VAD --> VP["ERes2NetV2\n192维个人声纹锁"]
    VAD --> ASR["自定义 ASR 接口\n(HTTP Whisper / SenseVoice / WS)"]
    VP --> BRIDGE["lingora_bridge.py\n本地智能桥接"]
    ASR --> BRIDGE
    BRIDGE --> FL["1ms 本地快车道\n+ 只读硬锁 + 应用备忘"]
    BRIDGE --> UIA["50ms 单点 UIA\n高危防误触探针"]
    FL --> CORE["sayhand.exe\n原生 Rust 桌面内核"]
    UIA --> CORE
    BRIDGE --> VLM["自有 VLM 网关\n(OpenAI Responses 兼容)"]
    VLM --> CORE
    CORE --> ISLAND["lingora_island.py\n极光 AI 灵动岛 + 托盘"]
```

---

## 📦 快速开始

### 环境要求
- Windows 10 / 11（x64，支持 Per-Monitor DPI 缩放）
- Python 3.11+（推荐 3.12）

### 1. 克隆项目并安装依赖

```powershell
git clone https://github.com/asd550511919-gif/lingora.git
cd lingora
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. 下载本地音频 ONNX 模型（SHA-256 严格校验）

```powershell
# 下载 FireRedVAD (~2.3MB) + ERes2NetV2 声纹模型 (~68.1MB)
python scripts/download_models.py

# 如果暂不需要个人声纹锁，可仅下载 FireRedVAD：
python scripts/download_models.py --vad-only
```

### 3. 获取原生桌面执行内核 `sayhand.exe`

本仓库不直接提交 25MB 二进制文件。请从上游项目 **[Lenfaa/sayhand](https://github.com/Lenfaa/sayhand)** 编译或下载 Release 中的 `sayhand.exe`，将其放置在项目根目录 `lingora/sayhand.exe`。

### 4. 配置你的视觉模型网关与 ASR 接口

打开程序后在 **`模型与网关`** 标签页直接填写即可（保存后自动使用 **Windows DPAPI** 加密存储），也可以参考 [.env.example](.env.example) 复制为 `.env` 配置：

**常用 ASR 语音识别接口参考（任选其一，无任何硬编码）：**

| 服务类型 | `LINGORA_ASR_URL` | `LINGORA_ASR_MODEL` | `ASR_API_KEY` |
| :--- | :--- | :--- | :--- |
| **OpenAI Whisper** | `https://api.openai.com/v1/audio/transcriptions` | `whisper-1` | 你的 OpenAI Key |
| **SiliconFlow SenseVoice** | `https://api.siliconflow.cn/v1/audio/transcriptions` | `FunAudioLLM/SenseVoiceSmall` | 你的硅基流动 Key |
| **Groq Whisper Turbo** | `https://api.groq.com/openai/v1/audio/transcriptions` | `whisper-large-v3-turbo` | 你的 Groq Key |
| **本地 Faster-Whisper / FunASR** | `http://127.0.0.1:8178/v1/audio/transcriptions` | `whisper-1` | 可留空 |
| **自定义 WebSocket 流式 ASR** | `ws://127.0.0.1:9000/ws/asr` | 按服务端要求 | 可选（Bearer Header） |

> 💡 WebSocket 流式协议约定：客户端发送 16kHz 单声道 PCM16 二进制音频帧，结束时发送 JSON `{"type": "end", "language": "zh", "model": "..."}`；服务端返回含 `{"text": "..."}` 或 `{"delta": "..."}` 的 JSON 消息即可（含 `"is_final": true` 或 `"type": "final"` 时立即结算）。

### 5. 启动与创建桌面快捷方式

```powershell
# 直接启动
python lingora.py

# 创建零黑框桌面快捷方式「灵言 Lingora.lnk」
powershell -ExecutionPolicy Bypass -File scripts\create_shortcut.ps1
```

---

## ⌨️ 常用快捷键与操作

- **`Esc × 2`**：硬件级立即急停当前任务、释放按键并停止 TTS 播报
- **`Ctrl + Alt + Shift + F9`**：开始 / 结束语音会话
- **`Ctrl + Alt + Shift + Enter`**：确认高风险操作（也可直接说“确认”）
- **`F8`**：在 `gateway_ptt` 档位下按住说话
- **最小化入托盘**：点击配置面板右上角 `—` 或 `托盘灵动岛` → 桌面仅保留顶部灵动岛；单击右下角托盘图标重新打开设置面板

---

## 🧪 运行测试

```powershell
python -m unittest discover -s tests -v
```

---

## 🙏 致谢与开源借鉴（Acknowledgements）

**灵言 · Lingora** 的诞生离不开以下优秀开源项目的贡献与启发，在此诚挚致谢：

1. **[Lenfaa/sayhand](https://github.com/Lenfaa/sayhand)**（MIT License）
   - 提供原生 Rust Windows 桌面控制执行内核（`sayhand.exe`）：DXGI 30fps 抓屏、14px 原生高清坐标网格、`show_press` 红圈十字局部放大纠偏、`look_closer`、不抢真实鼠标的 Pointer Lease 虚拟光标、Direct2D 屏幕标注、点击前五重防误点校验及 `Esc × 2` 硬件急停。
2. **[starixs/StarDive](https://github.com/starixs/StarDive)**
   - 提供了大量宝贵的工程架构与 Windows 底层设计参考：流式神经 `FireRedVAD` + `ERes2NetV2` 个人声纹锁、1ms 本地快车道、只读硬安全锁、按应用作用域备忘、260ms 推测性尾停探针、三档声学环境校准、Windows 锁屏自动停麦、50ms 本地单点 UIA 高危防误触、Win32 `JobObject` 防孤儿进程、`WDA_EXCLUDEFROMCAPTURE` 截屏隐身、UWP `CoreWindow` 穿透及 Windows DPAPI 本机加密。
3. **开源音频模型**
   - [FireRedVAD ONNX](https://huggingface.co/Mazino0/fire-red-streaming-vad-onnx)（FireRedTeam, Apache-2.0）
   - [3D-Speaker ERes2NetV2](https://github.com/k2-fsa/sherpa-onnx/releases/tag/speaker-recongition-models)（Alibaba DAMO Academy / k2-fsa sherpa-onnx, Apache-2.0）

完整许可声明见 [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md)。

---

## ☕ 赞赏支持 / Sponsor

如果 **灵言 · Lingora** 帮到了你，欢迎请作者喝杯咖啡，感谢支持开源持续迭代！

<div align="center">
  <img src="assets/sponsor_alipay.jpg" width="240" alt="支付宝赞赏码" />
  <br/>
  <sub>打开支付宝扫一扫支持开发者</sub>
</div>

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。请遵守当地法律法规与相关模型/服务的使用条款；任何涉及付款、交易、删除等不可逆操作建议保持 **`50ms 本地 UIA 高危防误触`** 开启。
