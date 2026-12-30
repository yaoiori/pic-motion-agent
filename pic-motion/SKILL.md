---
name: pic-motion
description: pic-motion 图片/壁纸动效 Agent Skill。帮助 Agent 选择效果、查看内置预览、检查环境、确认制作范围与预计耗时、调用桌面版或 CLI 制作视频，并核对成片。当用户要求用 pic-motion 把图片或壁纸做成动画、预览效果、估算耗时、批量制作或验收成片时使用。
license: CC-BY-4.0
compatibility: "Skill 文件与内置预览跨平台，可在 Windows/macOS/Linux 及支持 Agent Skills 的 iOS/iPadOS Agent 中加载；实际渲染依赖 pic-motion 运行时、Python 3.12–3.13（源码/CLI）、FFmpeg/FFprobe 和可用 HEVC 编码器。当前桌面版仅验证 Windows 10/11 x64；macOS/Linux 走源码/CLI 需自行适配与测试，iOS/iPadOS 通常只能预览和选择效果，本地渲染需电脑或远端环境。"
metadata:
  skill_version: "0.5.0"
  software_version: "0.5.0"
---

# pic-motion Agent Skill

帮助 AI Agent 使用 pic-motion，把静态图片或壁纸制作成动态效果视频，覆盖效果预览、环境检查、制作确认、渲染执行和成片验收。

软件本体、界面、安装包、便携版和发布资料位于独立软件仓库：<https://github.com/yaoiori/pic-motion>。

## 何时触发

- “用 pic-motion 把这张图片做成动画效果。”
- “帮我看看有哪些效果 / 先预览一下。”
- “这个效果要做多久？全部做要多久？”
- “把这些图片按某个效果批量制作。”
- “检查刚生成的视频能不能播放、分辨率和编码是否正确。”

## 制作流程

### 1. 先看预览，不盲目渲染

用户提出制作请求后，不要立即开始渲染。先询问是否查看效果预览：

1. 用户想快速了解时，先提供 **3 款推荐效果**：
   - 人物微动加强：`head-wave-motion`
   - 晨光金瓣花瓣：`mist-dawn-03`
   - 游丝弧带层次扫光：`wisp-arc-ribbon-60`
2. 用户想全面挑选时，读取并打开 `previews/previews-index.md`，再提供全部 **25 款效果**。
3. 用户已指定某一款效果时，可直接打开该效果的预览，不必强制浏览全部。
4. 用户明确不看预览时，再进入制作参数和耗时确认。

预览直接播放 `previews/` 中已有的 MP4，不要为了给用户看效果而重新渲染。一次只打开用户选中或当前讨论的效果；用户明确要求连续查看推荐效果时，再逐个播放，避免同时弹出多个播放器。

### 2. 制作前检查环境

正式渲染前先识别当前系统和执行环境；缺少依赖时先说明并安装或修复，复检通过后再渲染。

1. **Windows**：优先使用已安装的 pic-motion 桌面版或便携版；桌面版通常已包含运行时和 FFmpeg/FFprobe。源码/CLI 使用项目 `.venv\Scripts\python.exe -m wallpaper_studio.cli`。
2. **macOS / Linux**：Skill 文档和预览可正常加载；只有在 pic-motion 源码/CLI、Python 3.12–3.13、FFmpeg/FFprobe 和可用 HEVC 编码器均就绪时才能制作。使用 `.venv/bin/python -m wallpaper_studio.cli` 或已安装的 `pic-motion` 命令；不要假定存在 `.exe`、PowerShell、`C:\`、`D:\` 或 Windows 专用路径。
3. **iOS / iPadOS / 移动系统**：可加载 Skill、选择效果并播放内置预览；若宿主 Agent 不提供终端、本地文件执行或远端/桌面执行环境，不能在设备本机渲染。此时明确告知限制，并引导用户在 Windows/macOS/Linux 电脑或远端渲染环境完成制作。Android 若使用 Termux 等完整终端环境，可按 Linux 源码/CLI 路径自行验证。
4. **通用检查**：按当前 shell 检查 `python --version`（Windows 也可尝试 `py -3`）或 `python3 --version`、`ffmpeg -version`、`ffprobe -version`；同时确认源图可读、输出目录可写、磁盘空间充足，不得覆盖源图。
5. **编码器选择**：优先使用软件已验证的编码链路。Windows/Linux 的 NVIDIA 环境可探测 `hevc_nvenc`；macOS 可探测 `hevc_videotoolbox`；Linux 可探测 `hevc_vaapi`；无硬件编码时使用软件支持的 CPU `libx265`。若当前软件版本只支持 NVENC/x265，不要在 Skill 层伪造其他编码器参数；编码器不可用或软件未适配时，先报告并按软件仓库文档处理。
6. **缺失依赖**：缺少桌面版/CLI、Python 依赖、FFmpeg/FFprobe 或编码器时，先说明安装内容、用途和影响，再按软件仓库当前文档安装；安装后重新检查命令、依赖导入、编码器和版本。需要管理员权限、系统级安装、外部下载或来源不明安装包时，先获得用户确认。

### 3. 确认范围、参数和耗时

环境检查可与效果选择并行，但正式渲染前必须确认：

1. 源图片路径或图片数量；
2. 制作范围：指定效果、指定分类、全部 25 款，或先看预览；
3. 清晰度、画面比例、图片适配方式和输出目录；默认使用软件推荐的 1080p/16:9；
4. 预计耗时：优先使用软件内置估算、历史任务报告或实际渲染速度校准；没有真实数据时给出保守区间，并说明实际时间会受效果复杂度、分辨率、机器负载和编码状态影响；
5. 用户明确回复“确认开始 / 开始做 / 没问题，做吧”等指令后再制作。

如果用户只说“全部做”但没有提供图片、效果范围或输出参数，应先补齐关键信息，不要替用户默认批量渲染。

### 4. 执行制作

- Windows 普通用户优先使用桌面版；其他系统或源码环境使用软件仓库当前提供且已验证的 CLI，命令和路径按当前系统适配。
- 正式渲染通过桌面版或 CLI 完成，不使用界面自动化代替渲染。
- CLI 一次处理一个效果；分类或全部效果由 Agent 按效果 ID 顺序逐个调用，不要伪造批量参数。
- 多个效果默认顺序执行，便于失败隔离和进度核对；除非用户明确要求并发，否则不要同时启动多个重渲染任务。
- 长时间任务应后台运行并保存日志，不要伪造百分比，也不要把进程结束当成制作成功。
- 不覆盖用户源图，不删除用户文件，不擅自发布 Release、修改系统配置或清理回收站。

### 5. 成片验收

制作完成后至少核对：

1. 成片文件存在且大小非零，报告中的输出路径与实际文件一致；
2. 用 ffprobe 核对时长、分辨率、比例、帧率、视频流数量、编码和标签；
3. 必要时执行完整解码，确认视频流可正常读取；
4. 批量任务数量与用户确认的范围一致，失败项单独说明；
5. 无产物、空文件、解码失败、时长或分辨率不符时，不能汇报“已完成”。

## 效果预览库

本 Skill 自带 `previews/` 压缩预览库和 `previews/previews-index.md`，包含 25 款正式效果的中文名、效果 ID、分类和预览文件。

- 预览文件统一命名为 `<effect-id>.mp4`，可直接随 Agent Skill 分发包使用。
- 预览视频为 HEVC/hvc1，保留 1080p / 720p 档位；1080p 视频码率不低于 1900 kbps，720p 不低于 1000 kbps，只用于选择效果。
- 若当前系统、浏览器或播放器无法播放 HEVC/hvc1 预览，不要删除或改写内置原片；可复制到临时目录后用本机 FFmpeg 转一份 H.264 临时预览，或改用支持 HEVC 的播放器。临时转码只用于查看效果，不改变正式制作规格。
- 若宿主因包大小限制未携带 `previews/`，不要谎称内置；可从 GitHub 仓库 `pic-motion/previews/` 按需获取，或先展示 README 中的 3 个推荐视频。
- 正式制作使用当前软件版本的推荐输出规格；若用户安装的软件版本与本 Skill 不同，以软件版本、正式任务报告和 ffprobe 实测为准。

## 许可证

采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，详见 [LICENSE](https://github.com/yaoiori/pic-motion-agent/blob/main/LICENSE)。
