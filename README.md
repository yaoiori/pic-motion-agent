# 图片动效 pic-motion · Agent Skills

把图片或壁纸转换成效果视频，让精美图片和壁纸活动起来，栩栩如生。

本仓库是 pic-motion 的 Agent Skill，供支持 Agent Skills 的 AI 助手按需加载使用。

软件版本仓库：[pic-motion](https://github.com/yaoiori/pic-motion)

---

## 安装方式

把下面这句话直接发给你的 AI Agent，让它自行安装：

> 请帮我安装这个 Agent Skill：`https://github.com/yaoiori/pic-motion-agent`。

---

## 怎么做 · How to use

**AI 一键制作 → 图片转精美动画**

选择图片或壁纸，选择效果并预览，即可生成动态效果视频。

示例：“给我把这张图片做成动画效果，用这个 Skill：`pic-motion`。”

收到制作请求后，Agent 会先询问是否查看效果预览：可以先看 3 款推荐效果，也可以浏览全部 25 款效果；同时检查桌面版/CLI、运行依赖、FFmpeg/FFprobe 和输出目录，缺少依赖时先引导安装或修复。确认制作范围、参数、环境和预计耗时后再开始。

### 效果预览

仓库已内置 25 款正式效果的压缩预览视频，放在 [`pic-motion/previews/`](pic-motion/previews/)，并提供[精简预览目录](pic-motion/previews/previews-index.md)。预览用于快速选效果，不代表最终成片码率；正式制作默认使用 1080p/16:9、HEVC/hvc1、无音轨，并按软件推荐码率输出。

---

## 有哪些优势

- **轻量低占用**：体积小，占用系统资源少。
- **效果有差异**：程序化动效与通用剪辑软件的转场、滤镜形成差异化。
- **简单免费开源**：无广告、无繁琐流程，开箱即用。
- **无需大模型算力**：本地渲染，不依赖云端大模型。

---

## 技术原理 & 相关依赖

- **技术原理**：本地图片动效引擎、程序化帧渲染与 FFmpeg 编码流程。
- **输出基线**：v0.5.0 默认 1080p/16:9，可选 720p/4:3；正式成片为 HEVC/hvc1、无音轨，1080p 目标 1600kbps、720p 目标 1100kbps。
- **相关依赖与兼容版本**：以独立软件仓库说明为准；Agent 可加载 `pic-motion/SKILL.md` 中的兼容基线。
- **制作前检查**：Agent 会先确认桌面版/CLI、运行依赖、FFmpeg/FFprobe 和输出目录；缺少依赖时先安装或修复，复检通过后再制作。

---

## 许可证

采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，详见 [LICENSE](LICENSE)。
