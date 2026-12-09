# 天命打工人系统 (MoyuPet) · Windows 职场桌宠官方发布仓库

- **官方网站**：[https://moyupet.top](https://moyupet.top)
- **当前正式版**：`v1.0.59`（2026-12-09 发布，Windows 10 / 11 x64 安装包，约 `25.8 MB`）
- **最新版本下载**：[前往 Releases 页面](https://github.com/ping20000/moyu-pet-releases/releases/tag/v1.0.59)

> 本仓库仅公开托管《天命打工人系统 (MoyuPet)》的静态版本清单（`version.json`）、配置信息与 Windows 正式版安装包（GitHub Releases），不包含客户端源代码或任何密钥。

## 产品简介

**天命打工人系统（MoyuPet）** 是一款面向 Windows 10 / 11 电脑打工人的轻量桌面宠物与职场辅助工具（基于 Tauri v2 + Vue 3 + Rust 构建，日常内存占用约 28MB）：

- **实时动态秒薪**：严格按照国家人社部 `21.75 天`法定月计薪标准，实时跳动展示今日已赚、日薪、时薪与下班倒计时。
- **劳动法加班账簿**：支持工作日 1.5 倍、休息日 2 倍、法定节假日 3 倍加班核算，提供每月 36 小时加班红线提醒、未休年假补偿与 N+1 测算。
- **AI 狗头军师与汇报整理**：支持接入自己常用的大模型 API（DeepSeek、Google Gemini、Anthropic Claude、Kimi、通义千问、豆包、智谱及本地 Ollama / 各类 OpenAI 兼容反代网关，支持 Windows 系统代理直通），协助整理工作待办、周日报并导出 16:9 述职 `.pptx`，以及基于过往项目经历生成 PDF / Word / HTML 简历。
- **6 位实动桌宠与隐私护盾**：内置深蓝鲲鹏娘、元气豆芽妹、星芒双子少女、赤橙逻辑大小姐、翠影全能前辈、元气柴犬；支持键鼠交互、输密码自动捂眼遮蔽、全屏游戏自动降频、`Ctrl+Alt+H` 一键老板键隐形，以及纯本机 `127.0.0.1` OBS 透明直播源与 MCP 联动。

## 下载与校验 (v1.0.59)

| 下载通道 | 地址 |
|---|---|
| 官网国内直链（推荐） | [moyu-pet_1.0.59_x64-setup.exe (moyupet.top)](https://moyupet.top/dl/v1.0.59/moyu-pet_1.0.59_x64-setup.exe) |
| GitHub 官方直链 | [moyu-pet_1.0.59_x64-setup.exe (GitHub Releases)](https://github.com/ping20000/moyu-pet-releases/releases/download/v1.0.59/moyu-pet_1.0.59_x64-setup.exe) |
| 官网在线试玩与功能介绍 | [https://moyupet.top](https://moyupet.top) |

- **SHA-256 校验值 (`v1.0.59`)**：`f1003fab4608167f09cad244d012bad8fbb93ffcc2acd47244075dbdad3d7499`
- PowerShell 核验命令：
  ```powershell
  Get-FileHash .\moyu-pet_1.0.59_x64-setup.exe -Algorithm SHA256
  ```

### v1.0.59 更新日志
- 深度优化 144Hz/240Hz 高刷屏与待机性能：工位/经典模式严格 60FPS 封顶、静息无操作自动降频至 24FPS，大幅降低风扇转速与 GPU 占用
- 隐藏的控制中心星空、皮肤衣帽间预览与未打开的直播桌宠窗口彻底停表与懒加载，显著降低后台 CPU/GPU 与内存占用，并移除每帧鼠标模糊重绘
- 移除桌宠头顶粉红横条安抚进度条，保持界面简洁（安抚消气与爱心反馈正常保留）

## 隐私与安全说明

- **纯本机加密保存**：您的月薪、工时台账、待办、个人知识库与简历全部以 AES-256 加密保存在本地电脑中，不上传服务器；按登录微信安全指纹物理隔离。
- **一键静默升级**：客户端仅以只读静态 GET 请求拉取 `version.json`，核对 SHA-256 后完成更新，不携带设备指纹或个人数据。
- **Windows SmartScreen 提示说明**：独立开发者新版本未购置商业 EV 代码签名证书时，Windows 首次运行会提示「Windows 已保护你的电脑」，点击 **「更多信息」→「仍要运行」** 即可完成安装，安装包完整性可通过上方 SHA-256 自行核验。
