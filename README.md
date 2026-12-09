# 天命打工人系统 (MoyuPet) · Windows 职场桌面陪伴官方发布仓库

- **官方网站**：[https://moyupet.top](https://moyupet.top)
- **当前最新版本**：`v1.0.60`（2026-12-09 发布，Windows 10 / 11 x64 安装包，约 `25.8 MB`）
- **全部历史版本**：[前往 Releases 页面](https://github.com/ping20000/moyu-pet-releases/releases/tag/v1.0.60)

> 本仓库专用于发布「天命打工人系统 (MoyuPet)」的最新版本元数据（`version.json`）、官方离线安装包（Windows 安装程序及 GitHub Releases），不包含软件核心客户端及服务端源代码。

## 产品亮点

**天命打工人系统（MoyuPet）** 是一款专为 Windows 10 / 11 职场人打造的轻量级桌面与工位陪伴软件（基于 Tauri v2 + Vue 3 + Rust 构建，安装包仅约 28MB）：

- **实时秒薪与权益计算**：按法定国家人社部 `21.75 天` 法定月计薪标准，实时滚动展示今日已赚、日薪、时薪与下班倒计时。
- **灵魂工位桌面陪伴**：支持默认工位 1.5 倍、经典日 2 倍、法定节假日 3 倍加班计算，并提供每日 36 次小憩、零键鼠记录防作弊与 N+1 测算。
- **AI 职场军师与桌面生态**：支持自定义或兼容接口的大模型 API（DeepSeek、Google Gemini、Anthropic Claude、Kimi、通义千问、智谱、豆包以及 Ollama / 官方 OpenAI 兼容端点），支持 Windows 桌面生态联动、实时语音互动与一键导出 16:9 演示 `.pptx`，以及通过现成项目经验生成 PDF / Word / HTML 简历。
- **6 位个性桌宠工位与极简体验**：深蓝鲲鹏娘、元气柴犬、赤橙逻辑大小姐、元气豆芽妹、翠影全能前辈、玄墨纸灵齐聚工位，支持自由换肤、鼠标垫互动与切换转场、自定义快捷键、Ctrl+Alt+H 一键隐藏与自动更新，以及本地 `127.0.0.1` OBS 透明直播与 MCP 服务。

## 下载与校验 (v1.0.60)

| 下载方式 | 链接 |
|---|---|
| 国内高速直链（推荐） | [moyu-pet_1.0.60_x64-setup.exe (moyupet.top)](https://moyupet.top/dl/v1.0.60/moyu-pet_1.0.60_x64-setup.exe) |
| GitHub 官方直链 | [moyu-pet_1.0.60_x64-setup.exe (GitHub Releases)](https://github.com/ping20000/moyu-pet-releases/releases/download/v1.0.60/moyu-pet_1.0.60_x64-setup.exe) |
| 国内官网与在线体验 | [https://moyupet.top](https://moyupet.top) |

- **SHA-256 校验值（`v1.0.60`）**：`37aa95a79ab061f7147ad569d6315190068006a72809ee03168d81b3f7fdc64d`
- PowerShell 校验命令：
  ```powershell
  Get-FileHash .\moyu-pet_1.0.60_x64-setup.exe -Algorithm SHA256
  ```

### v1.0.60 更新日志
- 补齐「元气豆芽妹」与「翠影全能前辈」左右贴边偷看模式：拖到屏幕边缘松手自动隐藏工位外设、紧贴边框探头，其余透明区域自动物理穿透不挡桌面点击
- 统一全角色贴边偷看动画与换肤状态衔接，贴边态自动隐藏浮动键帽气泡并对齐粒子位置
- 优化高分屏（150%/200% DPI）贴边吸附灵敏度，拖至屏幕左右边缘松手更顺手干脆

## 安全与隐私承诺

- **本地数据加密保护**：您的月薪、工作台账、待办与个人知识库全部采用本地 AES-256 加密保存在本地电脑中，不上传服务器；支持登录微信号识别与物流整理。
- **透明更新机制**：每次更新前都会从官网 GET 请求拉取 `version.json`，核对 SHA-256 后完成更新，不附带流氓推广与无关软件。
- **Windows SmartScreen 提示说明**：独立开发者新版本未购买高额企业 EV 证书，首次安装弹出「Windows 已保护你的电脑」时，请点击 **「更多信息」 → 「仍要运行」** 即可安心安装，安装前也可先用上方 SHA-256 核对安装包。
