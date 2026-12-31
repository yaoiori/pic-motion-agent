<p align="center">
  <img src="../images/hero-banner.jpg" alt="pic-motion · Image Motion Agent Skills" width="920">
</p>

<p align="center">
<a href="../README.md">简体中文</a> · <strong>English</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square">
  <img alt="License CC BY 4.0" src="https://img.shields.io/badge/License-CC%20BY%204.0-000000?style=flat-square">
  <img alt="Python 3.12+" src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-Required-007808?style=flat-square&logo=ffmpeg&logoColor=white">
  <img alt="HEVC NVENC optional" src="https://img.shields.io/badge/HEVC-NVENC%20optional-E34F26?style=flat-square">
</p>

<div align="center">

# pic-motion · Image Motion Agent Skills

**Turn images and wallpapers into motion videos.**

[Install](#installation) · [How to use](#how-to-use) · [Previews](#previews) · [Packs](#companion-packs) · [FAQ](#faq)

</div>

This is the **pic-motion Agent Skill** for AI assistants that support Agent Skills.

Software repository: [pic-motion](https://github.com/yaoiori/pic-motion)

---

<a id="installation"></a>
## 🚀 Installation

Send this message to your AI agent:

> Please install this Agent Skill: `https://github.com/yaoiori/pic-motion-agent`.

---

<a id="how-to-use"></a>
## 🎬 How to use

Example: “Use the `pic-motion` Skill to turn this image into an animation.”

The agent confirms the image, effect, output settings, and environment before rendering.

<a id="previews"></a>
### Previews

The package includes 25 effect preview videos: [view all effects](../pic-motion/previews/previews-index.md).

Start with these 3:

**Portrait Motion Enhanced**

https://github.com/user-attachments/assets/0210ec4d-39df-4ba1-a4d6-91c252dfd64d

**Dawn Gold Petals**

https://github.com/user-attachments/assets/64aa923a-089b-499f-9c17-9fc554137530

**Wisp Arc Ribbon Light Sweep**

https://github.com/user-attachments/assets/424c9d62-d783-4057-9556-960c5f6801d3

---

## ✨ Why pic-motion

- **Different effects**: procedural motion, unlike ordinary filters; lightweight, low resource use, and no GPU requirement.
- **Simple and open source**: ad-free and easy to use; no large model required, with no extra video-generation tokens for rendering.

---

## 🧩 Technology and environment

- **Keywords**: Python, NumPy, Pillow, OpenCV, FFmpeg / FFprobe, HEVC / NVENC.
- **Compatibility**: the Skill and previews can load across platforms. The desktop build currently targets Windows. macOS / Linux source or CLI use needs Python 3.12–3.13 and FFmpeg / FFprobe. iOS / iPadOS can preview and select effects; rendering needs a computer or remote environment.

---

<a id="companion-packs"></a>
## 📦 Companion Packs

| Pack | Status | Location |
|---|---|---|
| 🎵 BGM Pack | 26 short music clips | [`companion-packs/bgm-pack`](../companion-packs/bgm-pack/) |
| 🌄 Wallpaper Pack | Planned | [`companion-packs/wallpaper-pack`](../companion-packs/wallpaper-pack/) |

Packs may move to separate repositories later. BGM is not added by default; the agent matches it only when requested.

---

<a id="faq"></a>
## 💬 FAQ

### 🪄 Want to create more animation effects yourself?

Tell your AI agent: “I want a cooler, more colorful, dynamic, and smooth XXX effect. Design a plan first, then make a batch.”

### 🪄 Do I need FFrames, Remotion, or Hyperframes?

Not required. They fit code-driven text, graphics, and transitions. pic-motion is image-first and focuses on making still images move naturally. They can be optional extensions for typography, titles, and extra effects, but the core workflow does not need to become code animation. This approach also works well with AI-generated images.

---

## 📄 License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), see [LICENSE](../LICENSE).
