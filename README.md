<p align="center">
  <img src="images/hero-banner.jpg" alt="pic-motion · 图片动效 Agent Skills" width="920">
</p>

<p align="center">
<strong>简体中文</strong> · <a href="i18n/README.en.md">English</a> · <a href="i18n/README.ja.md">日本語</a> · <a href="i18n/README.ko.md">한국어</a>
</p>

<p align="center">
  <a href="pic-motion/SKILL.md" title="当前 main 分支 Skill 版本：v0.51，以 SKILL.md 为准">
    <img alt="Skill version v0.51" src="https://img.shields.io/badge/Skill-v0.51-1F6FEB?style=flat-square">
  </a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square">
  <img alt="License CC BY 4.0" src="https://img.shields.io/badge/License-CC%20BY%204.0-000000?style=flat-square">
  <img alt="Python 3.12+" src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-Required-007808?style=flat-square&logo=ffmpeg&logoColor=white">
  <img alt="HEVC NVENC optional" src="https://img.shields.io/badge/HEVC-NVENC%20optional-E34F26?style=flat-square">
</p>

<div align="center">

# 图片动效 pic-motion · Agent Skills

**把图片或壁纸变成效果视频，让静态图片自然动起来；也适合数字艺术、社交媒体、素材与填充画面等场景。**

[安装](#-安装方式) · [怎么用](#-怎么做-how-to-use) · [效果预览](#-效果预览) · [素材包](#-配套素材包-companion-packs) · [FAQ](#-常见问题-faq)

</div>

这是 **pic-motion 的 Agent Skill**，可被支持 Agent Skills 的 AI 助手加载。

软件版仓库：[pic-motion](https://github.com/yaoiori/pic-motion)

---

## 🚀 安装方式

把这句话发给 AI Agent：

> 请帮我安装这个 Agent Skill：`https://github.com/yaoiori/pic-motion-agent`。

---

## 🎬 怎么做 · How to use

示例：“用 `pic-motion` 把这张图片做成动画。”

Agent 会先确认图片、效果、输出参数和运行环境，再开始渲染。

### 效果预览

文件包内置 25 款正式效果预览视频：[查看全部效果](pic-motion/previews/previews-index.md)。

推荐先看 3 款：

**人物微动加强**

https://github.com/user-attachments/assets/0210ec4d-39df-4ba1-a4d6-91c252dfd64d

**晨光金瓣花瓣**

https://github.com/user-attachments/assets/64aa923a-089b-499f-9c17-9fc554137530

**游丝弧带层次扫光**

https://github.com/user-attachments/assets/424c9d62-d783-4057-9556-960c5f6801d3

---

## ✨ 优势

- **差异化效果**：程序化动效，和不同滤镜；体积小、资源占用低，无显卡配置要求。
- **绿色便捷开源**：无广告、轻量化；无需各类模型，无算力需求，制作不消耗 token。

---

## 🧩 技术原理与环境

- **技术关键词**：Python、NumPy、Pillow、OpenCV、FFmpeg / FFprobe、HEVC / NVENC。
- **兼容性**：Skill 和预览可跨平台加载；桌面版当前面向 Windows。macOS / Linux 源码或 CLI 需 Python 3.12–3.13 和 FFmpeg / FFprobe；iOS / iPadOS 可预览和选效果，渲染需电脑或远端环境。

---

## 📦 配套素材包 · Companion Packs

| 素材包 | 状态 | 位置 |
|---|---|---|
| 🎵 背景音乐素材包 | 26 条短配乐片段 | [`companion-packs/bgm-pack`](companion-packs/bgm-pack/) |
| 🌄 壁纸素材包 | 规划中 / Planned | [`companion-packs/wallpaper-pack`](companion-packs/wallpaper-pack/) |

素材包后续可迁移到独立仓库。背景音乐默认不添加，用户明确要求后再匹配。

---

## 💬 常见问题 · FAQ

### 🪄 想自己尝试制作更多视频动画效果，怎么操作？

告诉 AI Agent：“我想要更酷炫 / 华丽 / 动感 / 流畅丝滑的 XXX 效果，先设计方案，再制作一批。”

### 🪄 有必要结合 FFrames、Remotion、Hyperframes 来增加动画制作吗？

不是必需。它们适合代码驱动的文字、图形和转场动画；pic-motion 以图片为主体，重点是让静态图片自然动起来。这些工具可作为后续字体排版、标题和额外特效的扩展；pic-motion 更适合承接 AI 绘图生成的图片素材。

---

## 📄 许可证

采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，详见 [LICENSE](LICENSE)。
