# Wallpaper Pack / 壁纸素材包

**Status / 状态：Planned / 规划中。**

Reserved for wallpapers and background images that can be used as pic-motion input images.

这里预留壁纸/背景素材包位置，供用户快速选择图片制作动效视频，也方便 Agent 按题材、比例和风格推荐输入素材。

## Recommended structure / 建议目录

```text
wallpaper-pack/
├── images/
│   ├── 16x9/              # Desktop and video-friendly landscape images
│   ├── 4x3/               # Older landscape ratio
│   └── 9x16/              # Portrait / mobile wallpapers
├── wallpaper-manifest.json
└── LICENSE-ASSETS.md
```

## Manifest fields / 清单字段

For each image, record at least:

- `id`: stable file ID, such as `wallpaper-001`;
- `file`: relative image path;
- `width`, `height`, `aspect_ratio`;
- `orientation`: landscape, portrait, or square;
- `category` and `tags`: nature, city, space, abstract, anime, minimal, etc.;
- `source`, `author`, and `license`;
- `attribution`: required credit text;
- `sha256`: file checksum.

## Policy / 收录要求

- Only include self-created, CC0, CC BY, or explicitly licensed wallpapers.
- Do not include copyrighted screenshots, illustrations, photography, or downloaded wallpaper collections without permission.
- Keep original high-resolution files in a separate release or external repository if the Agent Skill package becomes too large.
- The pack is optional and does not replace user-supplied images.
