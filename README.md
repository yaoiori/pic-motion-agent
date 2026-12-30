<div align="center">

# 图片动效 pic-motion · Agent Skills

**把图片或壁纸转换成效果视频，让精美图片和壁纸活动起来，栩栩如生。**

[安装方式](#-安装方式) · [怎么做](#-怎么做-how-to-use) · [效果预览](#-效果预览) · [配套素材包](#-配套素材包-companion-packs) · [FAQ](#-常见问题-faq)

</div>

本仓库是 **pic-motion 的 Agent Skill**，供支持 Agent Skills 的 AI 助手按需加载使用。

软件版本仓库：[pic-motion](https://github.com/yaoiori/pic-motion)

---

## 🚀 安装方式

把下面这句话直接发给 AI Agent，让它自行安装：

> 请帮我安装这个 Agent Skill：`https://github.com/yaoiori/pic-motion-agent`。

---

## 🎬 怎么做 · How to use

**AI 一键制作 → 图片转精美动画**

示例：“给我把这张图片做成动画效果，用这个 Skill：`pic-motion`。”

收到制作请求后，Agent 会先和你确认：

1. 使用哪张图片或壁纸；
2. 选择哪款效果：可以先看 3 款推荐预览，也可以浏览全部 25 款；
3. 制作范围、输出参数和预计耗时；
4. 运行环境与依赖是否就绪，缺少时先修复再制作。

你确认后，Agent 再开始制作，不会直接盲目渲染。

### 效果预览

文件包内置 25 款正式效果预览视频：

- 打开[效果预览目录](pic-motion/previews/previews-index.md)查看全部效果。

推荐先看 3 款：

**人物微动加强**

https://github.com/user-attachments/assets/0210ec4d-39df-4ba1-a4d6-91c252dfd64d

**晨光金瓣花瓣**

https://github.com/user-attachments/assets/64aa923a-089b-499f-9c17-9fc554137530

**游丝弧带层次扫光**

https://github.com/user-attachments/assets/424c9d62-d783-4057-9556-960c5f6801d3

---

## ✨ 有哪些优势

- **差异化效果**：体积小、占用系统资源少；程序化动效与通用剪辑软件的转场、滤镜形成差异化。
- **简单免费开源**：无广告、无繁琐流程，简单方便。
- **无需大模型算力**：本地渲染，不依赖云端大模型。

---

## 🧩 技术原理与环境

- **技术关键词**：Python、NumPy、Pillow、OpenCV、FFmpeg / FFprobe、HEVC / NVENC。
- **兼容性**：Skill 与预览可跨平台加载；当前桌面版面向 Windows，macOS / Linux 走源码 / CLI 时需 Python 3.12–3.13 与 FFmpeg / FFprobe；iOS / iPadOS 可预览选择，本机渲染需电脑或远端环境。

---

## 📦 配套素材包 · Companion Packs

| 素材包 | 状态 | 位置 |
|---|---|---|
| 🎵 背景音乐素材包 | 已提供 26 条原创 CC0 配乐 | [`companion-packs/bgm-pack`](companion-packs/bgm-pack/) |
| 🌄 壁纸素材包 | 规划中 / Planned | [`companion-packs/wallpaper-pack`](companion-packs/wallpaper-pack/) |

素材包后续可迁移到独立仓库。公开发布的素材仅使用自有、CC0、CC BY 或已明确授权的内容；背景音乐默认不添加，用户明确要求后再匹配合成。

---

## 💬 常见问题 · FAQ

### 💡 想自己尝试制作更多视频动画效果，怎么操作？

👤 告知 AI AGENT：“我想要更酷炫/更华丽/更动感/流畅丝滑的 XXX 效果，给我设计下方案，并且制作一批。”

### ❓ 有必要结合 FFrames、Remotion、Hyperframes 来增加动画制作吗？

**A：** 不是必需。它们更适合做代码驱动的文字、图形和转场动画；pic-motion 则以图片为主体，重点是让静态图片和壁纸自然动起来。后续可把这些框架作为可选扩展，用来补充字体排版、标题和额外特效，但不建议把核心流程改成代码动画视频。相比纯代码动画，本流程更适合承接 AI 绘图生成的图片素材。

---

## 📄 许可证

采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，详见 [LICENSE](LICENSE)。
