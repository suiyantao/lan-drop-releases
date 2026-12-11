# LanDrop — 跨平台局域网传输助手

**LanDrop** 是一款轻量、安全、开箱即用的跨平台局域网文件与文本传输工具，支持 **macOS、Windows、Linux 与 Android** 设备在局域网内高速互传，无需登录、不经过公网服务器。

---

## 核心特性

- **全平台互通**：支持 macOS（Apple Silicon / Intel）、Windows、Linux 及 Android，同一局域网内自动发现设备，也支持手动输入 IP 连接。
- **端到端加密传输**：全程采用 TLS 1.3 加密，配合 6 位安全短码校验与信任设备白名单，防止误传或中间人风险。
- **高速稳定传输**：支持 4MB 分块断点续传、流式 SHA-256 校验与异常自动重试，轻松应对大文件与上万文件的大文件夹。
- **多设备群发与文本快传**：可同时选中多台设备批量发送文件，或一键发送剪贴板文本。
- **网页快传（Web Drop）**：桌面端可生成局域网临时访问链接与二维码，未安装客户端的设备通过浏览器即可收发文件。
- **应用内自动更新**：桌面端支持签名校验的一键增量/安装包更新，Android 端支持应用内检查新版本并下载安装。

---

## 下载与安装

前往 [**Releases 页面**](https://github.com/suiyantao/lan-drop-releases/releases/latest) 下载对应平台安装包：

| 平台 | 推荐安装包 | 说明 |
| :--- | :--- | :--- |
| **Windows (x64)** | `LanDrop_*_x64-setup.exe` | 推荐使用 NSIS 安装包（亦提供 `.msi` 安装包） |
| **macOS (Apple Silicon)** | `LanDrop_*_aarch64.dmg` | 适用于 M1 / M2 / M3 / M4 芯片 Mac |
| **macOS (Intel)** | `LanDrop_*_x64.dmg` | 适用于 Intel 芯片 Mac |
| **Linux (x64)** | `LanDrop_*_amd64.AppImage` | 亦提供 `.deb` 与 `.rpm` 安装包 |
| **Android (arm64)** | `LanDrop_*_arm64.apk` | 下载后直接安装，建议允许「安装未知应用」以支持后续应用内更新 |

> **提示**：
> - **macOS 首次打开**：如系统提示“已损坏”或“无法验证开发者”，可在终端执行 `xattr -cr /Applications/LanDrop.app` 后再打开。
> - **Windows 首次运行**：如弹出 Windows 防火墙提示，请勾选允许「专用网络」访问，以确保局域网设备发现与传输正常。

---

## 自动更新

安装后无需反复手动下载新版本：
- 应用启动时会自动检查最新版本，也可随时在 **偏好设置 → 检查更新** 中手动触发。
- 本仓库仅用于托管各平台正式安装包与自动更新清单（`latest.json`）。
