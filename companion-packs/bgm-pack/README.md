# BGM Pack / 背景音乐素材包

**Status / 状态：Planned / 规划中。**

Reserved for royalty-free or explicitly licensed background music that can be used with pic-motion effect videos.

这里预留可合法再分发的背景音乐素材包位置，供 Agent 在用户明确要求配乐时按视频时长、风格和情绪匹配。

## Recommended structure / 建议目录

```text
bgm-pack/
├── audio/                 # MP3, M4A, WAV or other common audio files
├── bgm-manifest.json      # Duration, mood, source, license and SHA256
└── LICENSE-ASSETS.md      # Asset-by-asset license and attribution
```

## Manifest fields / 清单字段

For each track, record at least:

- `id`: stable file ID, such as `bgm-001`;
- `file`: relative audio path;
- `duration_seconds`: measured with FFprobe;
- `mood` and `tags`: calm, piano, sad, playful, cinematic, instrumental, etc.;
- `source`: original source or creator;
- `license`: CC0, CC BY, self-created, or explicit commercial/redistribution license;
- `attribution`: required credit text;
- `sha256`: file checksum.

## Policy / 收录要求

- Do not include commercial songs, game soundtracks, or mixed-source clips unless redistribution rights are confirmed.
- Keep audio files reasonably small for Agent Skill distribution; prefer 96–192 kbps AAC/MP3 when quality is sufficient.
- The main Skill remains audio-off by default. BGM is added only after the user explicitly requests it.
