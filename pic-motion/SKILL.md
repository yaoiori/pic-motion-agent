---
name: pic-motion
description: "pic-motion is an Agent Skill for turning still images or wallpapers into animated effect videos. It helps agents choose from 25 effects in 7 categories, play built-in preview videos, check the runtime environment, confirm scope/parameters/ETA, run the desktop or CLI workflow, and verify final videos. Use for requests such as making an image animate, previewing effects, estimating render time, batch rendering, checking output quality, or adding user-provided/authorized background music. Chinese triggers include 用 pic-motion 做动画、把图片做成效果视频、有哪些效果、先看看效果、多久能做完、批量制作、加背景音乐."
license: CC-BY-4.0
compatibility: "Skill files and previews load on Windows, macOS, Linux, and compatible iOS/iPadOS agents. Rendering requires the pic-motion runtime, Python 3.12–3.13 for source/CLI mode, FFmpeg/FFprobe, and an HEVC encoder. The desktop build is verified on Windows 10/11 x64; macOS/Linux source/CLI needs adaptation and testing. iOS/iPadOS can preview and select effects; local rendering needs a computer or remote environment."
metadata:
  skill_version: "0.51"
  software_version: "0.51"
---

# pic-motion Agent Skill / pic-motion 智能体技能

**Language policy / 语言策略:** Agent-facing instructions are English-first. Chinese is retained for trigger phrases, user-facing examples, and effect display names. Stable effect IDs and file names are authoritative. / Agent 指令以英文为主，中文用于触发词、用户话术和效果名；稳定效果 ID 与文件名为准。

Use this Skill to help an AI agent use pic-motion to turn static images or wallpapers into animated effect videos. The workflow covers preview selection, environment checks, production confirmation, rendering, and output QA.

本 Skill 帮助 AI Agent 使用 pic-motion，把静态图片或壁纸制作成动态效果视频，覆盖效果预览、环境检查、制作确认、渲染执行和成片验收。

The desktop application, installer, portable build, and release materials are maintained in the separate software repository: <https://github.com/yaoiori/pic-motion>.

软件本体、界面、安装包、便携版和发布资料位于独立软件仓库：<https://github.com/yaoiori/pic-motion>。

## When to use / 何时触发

- “Use pic-motion to animate this image.” / “用 pic-motion 把这张图片做成动画效果。”
- “Show me the available effects / preview them.” / “帮我看看有哪些效果 / 先预览一下。”
- “How long will this effect take? What about all effects?” / “这个效果要做多久？全部做要多久？”
- “Batch-process these images with a selected effect.” / “把这些图片按某个效果批量制作。”
- “Check whether the generated video is playable and has the correct resolution and codec.” / “检查刚生成的视频能不能播放、分辨率和编码是否正确。”
- “Add background music to this video using my own music / an authorized library.” / “用我自己的音乐或已授权素材给视频加背景音乐。”

## Production workflow / 制作流程

### 1. Preview first; do not render blindly / 先看预览，不盲目渲染

After a production request, do not start rendering immediately. Ask whether the user wants to inspect effect previews.

用户提出制作请求后，不要立即渲染，先询问是否查看效果预览。

1. For a quick choice, recommend these **3 effects / 3 款推荐效果**:
   - Head motion enhancement / 人物微动加强：`head-wave-motion`
   - Morning-light golden petals / 晨光金瓣花瓣：`mist-dawn-03`
   - Wisp arc ribbon sweep / 游丝弧带层次扫光：`wisp-arc-ribbon-60`
2. For full browsing, read and open `previews/previews-index.md`, which lists all **25 effects / 25 款效果**.
3. If the user names one effect, open that preview directly; do not force the recommendation flow.
4. If the user explicitly skips previews, move to parameter and ETA confirmation.

Play the existing MP4 files in `previews/`; do not re-render videos just to show previews. Open only the selected or currently discussed effect. Open the three recommendations one by one only when the user explicitly asks to see all three.

预览直接播放 `previews/` 中已有 MP4，不要为了展示效果重新渲染。一次只打开当前讨论的效果；用户明确要求连续看三款推荐时，再逐个播放，避免同时弹出多个播放器。

### 2. Check the environment before rendering / 制作前检查环境

Identify the operating system and execution environment before formal rendering. Explain missing dependencies, install or repair them, and re-check before rendering.

正式渲染前先识别系统和执行环境；缺少依赖时先说明并安装或修复，复检通过后再渲染。

1. **Windows:** Prefer the installed pic-motion desktop or portable build; it normally includes the runtime and FFmpeg/FFprobe. Source/CLI mode uses `.venv\Scripts\python.exe -m wallpaper_studio.cli`.
2. **macOS / Linux:** Skill documents and previews load normally. Production is possible only when the pic-motion source/CLI, Python 3.12–3.13, FFmpeg/FFprobe, and a usable HEVC encoder are ready. Use the verified Python CLI entry point from the software repository or the installed `pic-motion` command. Do not assume Windows executable names, PowerShell, or Windows-only path conventions.
3. **iOS / iPadOS / mobile:** The Skill can load, list effects, and play bundled previews. If the host agent provides no terminal, local file execution, or remote/desktop execution environment, local rendering is unavailable. Explain the limitation and guide the user to a Windows/macOS/Linux computer or remote rendering environment. Android with a full terminal such as Termux may follow the Linux source/CLI path after validation.
4. **Generic checks:** Run `python --version` (or `py -3` on Windows), `python3 --version`, `ffmpeg -version`, and `ffprobe -version` according to the current shell. Confirm source images are readable, the output directory is writable, and disk space is sufficient. Never overwrite source images.
5. **Encoder selection:** Prefer the encoder chain verified by the software. On Windows/Linux with NVIDIA, probe `hevc_nvenc`; on macOS, probe `hevc_videotoolbox`; on Linux, probe `hevc_vaapi`. Fall back to CPU `libx265` when no hardware encoder is available. Do not invent encoder parameters unsupported by the current software version; report the limitation and follow the software repository documentation.
6. **Missing dependencies:** Before installing a desktop build, Python dependencies, FFmpeg/FFprobe, or encoders, explain what will be installed, why it is needed, and its impact. Re-check commands, dependency imports, versions, and encoders afterward. Obtain user confirmation for administrator rights, system-level installation, external downloads, or untrusted installers.

### 3. Confirm scope, parameters, and ETA / 确认范围、参数和耗时

Environment checks may run in parallel with effect selection, but confirm the following before formal rendering:

环境检查可与效果选择并行，但正式渲染前必须确认：

1. Source image paths or image count. / 源图片路径或数量。
2. Production scope: one effect, one category, all 25, or preview first. / 制作范围。
3. Resolution, aspect ratio, fit mode, and output directory. The default is the software-recommended 1080p/16:9. / 清晰度、比例、适配方式和输出目录；默认 1080p/16:9。
4. ETA: prefer built-in estimates, historical job reports, or measured render speed. Without real data, provide a conservative range and explain that complexity, resolution, machine load, and encoding can change actual time. / 预计耗时：优先使用软件估算、历史报告或实测速度；没有真实数据时给保守区间。
5. Start only after an explicit confirmation such as “confirm start”, “start”, or “OK, do it”. / 用户明确确认开始后再制作。

If the user says only “do all” without images, scope, or output parameters, collect the missing information instead of defaulting to a batch render. / 只说“全部做”但缺少图片、范围或参数时，先补齐关键信息，不要擅自批量渲染。

### 4. Execute production / 执行制作

- Windows end users should prefer the desktop build. Other systems or source environments should use the current verified CLI from the software repository, adapting commands and paths to the OS.
- Use the desktop build or CLI for rendering; do not replace rendering with UI automation.
- The CLI handles one effect at a time. For a category or all effects, loop over effect IDs in order; do not invent a batch parameter.
- Run multiple effects sequentially by default for failure isolation and progress checking. Do not start multiple heavy render jobs concurrently unless explicitly requested.
- Run long tasks in the background with logs. Do not fake percentages, and do not treat process exit as success.
- Do not overwrite source images, delete user files, publish Releases, change system configuration, or empty the recycle bin without explicit authorization.

### 5. Verify the output / 成片验收

After production, check at least:

1. The output file exists and is non-zero; the report output path matches the actual file.
2. Use ffprobe to verify duration, resolution, aspect ratio, frame rate, stream count, codec, and tags.
3. Run a full decode when necessary to confirm the video stream is readable.
4. Batch output count matches the confirmed scope; list failed items separately.
5. Do not report “completed” when there is no output, an empty file, decode failure, or mismatched duration/resolution.
6. If local motion analysis is available, record low-resolution grayscale MAD, first/last-frame difference, and closure ratio as advisory metrics only. They do not replace ffprobe, full decode, contact-sheet review, or visual approval; closure ratios are unstable when motion is nearly zero.

如启用本地运动分析，可记录低分辨率灰度 MAD、首末帧差和闭环比值作为参考指标；这些指标不能替代 ffprobe、全片解码、接触表和人工目检，运动极弱时闭环比值不宜单独解读。

## Preview library / 效果预览库

The Skill includes a compressed `previews/` library and `previews/previews-index.md` with Chinese display names, stable effect IDs, categories, and preview files for all 25 official effects.

本 Skill 自带 `previews/` 压缩预览库和 `previews/previews-index.md`，包含 25 款正式效果的中文名、稳定 ID、分类和预览文件。

- Preview files use `<effect-id>.mp4` and can be distributed with the Agent Skill package.
- Previews are HEVC/hvc1 with 1080p/720p tiers; 1080p bitrate is at least 1900 kbps and 720p at least 1000 kbps. They are for effect selection only.
- If the current system, browser, or player cannot play HEVC/hvc1 previews, do not delete or rewrite the bundled originals. Copy a preview to a temporary directory and transcode an H.264 copy with local FFmpeg, or use an HEVC-capable player. Temporary transcoding is only for preview and does not change final-production specifications.
- If the package omits `previews/` because of size limits, do not claim they are bundled. Fetch them from the GitHub repository under `pic-motion/previews/` when available, or show the three recommended videos from the README first.
- Final production uses the recommended output specification of the installed software version. If the installed version differs from this Skill, defer to the software version, formal job report, and actual ffprobe result.

## Effect design and replication / 效果设计与复刻

When the user asks how an effect is made, how to replicate it, or how to adjust rhythm, light, particles, or masks, read [`references/effect-design.md`](references/effect-design.md). For the v0.51 mechanism supplement, also read [`references/v051-motion-mechanisms.md`](references/v051-motion-mechanisms.md), which covers closed-loop phase, tone-before-particle compositing, soft-ROI exemption, particle wrap, two-stage mist, and advisory motion QC.

当用户询问效果制作、复刻、节奏/光效/粒子/蒙版调整或新动效设计时，读取 [`references/effect-design.md`](references/effect-design.md)；v0.51 机制补充见 [`references/v051-motion-mechanisms.md`](references/v051-motion-mechanisms.md)，涵盖整数周期闭环、tone 先于 particle 合成、软 ROI 单效果豁免、粒子屏幕回绕、两段式雾效和参考性运动 QC。

The design document guides effect selection, visual replication, and parameter adjustment. Formal rendering, environment checks, ETA confirmation, and technical output QA still follow this Skill’s production workflow. It is not a software installation or packaging guide.

## Optional background music / 可选背景音乐

Do not add audio by default. If the user explicitly requests BGM, use a verified bundled companion pack only when its manifest and license are available, or music the user provides / an authorized library.

默认不添加音轨；用户明确要求背景音乐时，仅在清单和许可证齐全时使用已核实的内置配套素材包，其次使用用户提供或已授权的配乐。

The source repository may contain audio under `companion-packs/bgm-pack/`. Use those files only when a manifest, source attribution, license, and redistribution rights are present and verified; otherwise use music the user provides or an authorized library. A release ZIP copies a verified pack to `assets/bgm/` only when that pack is explicitly included in the package.

源码仓库可能在 `companion-packs/bgm-pack/` 存放音频；只有在清单、来源署名、许可证和再分发权利齐全并核实后才能使用。否则使用用户提供或已授权的配乐。只有发布 ZIP 明确包含已核实素材包时，才会将其复制到 `assets/bgm/`。

1. Probe the video duration and choose the shortest track that is at least as long, or loop the longest candidate for overlong videos.
2. Filter by requested mood; if no mood is given, choose from the effect atmosphere.
3. Keep the video stream unchanged when possible and encode AAC 192 kbps, 48 kHz stereo with FFmpeg.
4. Apply a short fade-in and a 0.5s fade-out aligned to the video duration; write a new output file and never overwrite the source video.
5. Verify one video stream, one audio stream, matching duration, successful decode, and non-silent audio.
6. Do not bundle or redistribute third-party music in the public Skill unless redistribution rights are confirmed. Do not assume files in the source tree are CC0 until the manifest and license are present.

## License / 许可证

The Skill content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as stated in [LICENSE](https://github.com/yaoiori/pic-motion-agent/blob/main/LICENSE).
