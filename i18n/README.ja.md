<p align="center">
  <img src="../images/hero-banner.jpg" alt="pic-motion · 画像モーション Agent Skills" width="920">
</p>

<p align="center">
<a href="../README.md">简体中文</a> · <a href="README.en.md">English</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a>
</p>

<p align="center">
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square">
  <img alt="License CC BY 4.0" src="https://img.shields.io/badge/License-CC%20BY%204.0-000000?style=flat-square">
  <img alt="Python 3.12+" src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-Required-007808?style=flat-square&logo=ffmpeg&logoColor=white">
  <img alt="HEVC NVENC optional" src="https://img.shields.io/badge/HEVC-NVENC%20optional-E34F26?style=flat-square">
</p>

<div align="center">

# pic-motion · 画像モーション Agent Skills

**画像や壁紙を効果動画に変換し、静止画を自然に動かします。デジタルアート、SNS、ストック素材、フィラー動画にも適しています。**

[インストール](#installation) · [使い方](#how-to-use) · [プレビュー](#previews) · [素材パック](#companion-packs) · [FAQ](#faq)

</div>

このリポジトリは、Agent Skills に対応した AI アシスタントが読み込む **pic-motion Agent Skill** です。

ソフトウェア版リポジトリ：[pic-motion](https://github.com/yaoiori/pic-motion)

---

<a id="installation"></a>
## 🚀 インストール

次のメッセージを AI エージェントに送ってください。

> この Agent Skill をインストールしてください：`https://github.com/yaoiori/pic-motion-agent`。

---

<a id="how-to-use"></a>
## 🎬 使い方

例：「`pic-motion` Skill を使って、この画像をアニメーションにしてください。」

エージェントは、画像、効果、出力設定、環境を確認してからレンダリングします。

<a id="previews"></a>
### プレビュー

パッケージには効果プレビュー動画 25 本を収録しています。[全効果を見る](../pic-motion/previews/previews-index.md)。

最初に見るおすすめ 3 点：

**人物微動強化**

https://github.com/user-attachments/assets/0210ec4d-39df-4ba1-a4d6-91c252dfd64d

**晨光金瓣花びら**

https://github.com/user-attachments/assets/64aa923a-089b-499f-9c17-9fc554137530

**游絲弧帯レイヤードライトスイープ**

https://github.com/user-attachments/assets/424c9d62-d783-4057-9556-960c5f6801d3

---

## ✨ pic-motion の特長

- **差別化されたエフェクト**: プロシージャルアニメーション、一般的なフィルターとは異なります。ファイルサイズが小さく、リソース消費が少なく、特別なグラボは不要です。
- **軽量で便利なオープンソース**: 広告なし、軽量。モデル不要、計算資源も消費せず、作成時にトークンを消費しません。

---

## 🧩 技術と環境

- **キーワード**：Python、NumPy、Pillow、OpenCV、FFmpeg / FFprobe、HEVC / NVENC。
- **互換性**：Skill とプレビューは複数プラットフォームで読み込めます。現在のデスクトップ版は Windows 向けです。macOS / Linux のソース / CLI 利用には Python 3.12–3.13 と FFmpeg / FFprobe が必要です。iOS / iPadOS ではプレビューと効果選択が可能で、レンダリングには PC またはリモート環境が必要です。

---

<a id="companion-packs"></a>
## 📦 素材パック

| 素材パック | 状態 | 場所 |
|---|---|---|
| 🎵 BGM パック | 短い楽曲クリップ 26 本 | [`companion-packs/bgm-pack`](../companion-packs/bgm-pack/) |
| 🌄 壁紙パック | 準備中 | [`companion-packs/wallpaper-pack`](../companion-packs/wallpaper-pack/) |

素材パックは将来、別リポジトリへ移動できます。BGM は既定では追加せず、要求された場合のみ使用します。

---

<a id="faq"></a>
## 💬 FAQ

### 🪄 自分で新しい動画効果を作りたい場合は？

AI エージェントにこう伝えてください：「よりかっこよく、華やかで、ダイナミックで、なめらかな XXX 効果を作りたいです。まず設計案を出して、まとめて制作してください。」

### 🪄 FFrames、Remotion、Hyperframes を組み合わせる必要はありますか？

必須ではありません。これらはコード駆動のテキスト、グラフィック、トランジションに適しています。pic-motion は画像を主体とし、静止画を自然に動かすことに重点を置いています。これらのツールは、今後のフォント排版、タイトル、追加エフェクトの拡張として使えます。pic-motion は AI 画像生成で作った素材との相性が良い構成です。

---

## 📄 ライセンス

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。詳細は [LICENSE](../LICENSE) を参照してください。
