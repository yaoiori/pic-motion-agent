# BGM Pack / 背景音乐素材包

**Status / 状态：Available · CC0 1.0 / 已提供，CC0 1.0。**

This pack contains **26 original procedural background-music clips** for pic-motion videos. They are generated for this repository and contain no third-party game music, commercial songs, recordings, samples, or recognizable copyrighted melodies.

本素材包包含 **26 条原创程序化背景音乐片段**，供 pic-motion 视频配乐使用。素材为本仓库生成，不包含第三方游戏音乐、商业歌曲、录音、采样或可识别的受版权保护旋律。

## Contents / 内容

- [`audio/`](audio/)：26 个 MP3 文件，48 kHz、立体声、128 kbps。
- [`bgm-manifest.json`](bgm-manifest.json)：时长、风格、标签、SHA256、授权和建议匹配视频时长。
- [`LICENSE-AUDIO.md`](LICENSE-AUDIO.md)：CC0 1.0 授权与来源声明。

## Mood groups / 风格分组

| Group / 分组 | Count / 数量 | Best for / 适合场景 |
|---|---:|---|
| `piano-calm` · Calm piano / 安静钢琴 | 7 | Mist, dawn, water mirror, portrait micro-motion / 柔雾、晨光、水镜、人物微动 |
| `playful-game` · Playful game / 轻快游戏 | 7 | Block assembly, particles, rhythmic transitions / 块状吸附、粒子花瓣、节奏转场 |
| `sad-emotional` · Sad emotional / 伤感抒情 | 6 | Emotional, nostalgic, slow drift / 抒情、回忆感、慢漂移 |
| `ambient-instrumental` · Ambient instrumental / 氛围器乐 | 6 | Atmosphere, galaxy, neon, long fusion clips / 氛围、星河、霓虹、长融合片段 |

## Duration mapping / 时长匹配

Clips are about `video duration + 0.5s`, leaving room for the ending fade-out. The manifest field `suggested_video_duration_sec` gives the recommended video length.

素材时长约为“视频时长 + 0.5 秒”，为片尾淡出预留余量；清单中的 `suggested_video_duration_sec` 是建议匹配的视频时长。

| Clip duration / 素材时长 | Count / 数量 | Suggested video / 建议视频时长 |
|---:|---:|---:|
| 5.5s | 1 | 5.0s |
| 6.5s | 1 | 6.0s |
| 8.0s | 1 | 7.5s |
| 8.5s / 8.524s | 15 | 8.0s |
| 10.5s / 10.524s | 6 | 10.0s |
| 12.5s | 1 | 12.0s |
| 16.5s | 1 | 16.0s |

MP3 frame granularity may show `8.524s` or `10.524s`; this is normal.

## Agent usage / Agent 使用方式

1. Probe the final video duration with `ffprobe`.
2. Read `bgm-manifest.json` and choose the shortest clip whose duration is at least the video duration.
3. Filter by the user’s requested mood; if no mood is given, choose from the effect atmosphere.
4. Mux to a **new file** with FFmpeg. Copy the video stream when possible and encode AAC audio.
5. Apply a short fade-in and a 0.5s fade-out aligned to the video duration.
6. Verify one video stream, one audio stream, matching duration, successful decode, and non-silent audio.

背景音乐默认关闭；只有用户明确要求“加背景音乐 / BGM / 配乐”时才处理。不要覆盖源视频。

## Manual FFmpeg example / 手动合成示例

Replace `INPUT.mp4`, `bgm-01.mp3`, `DURATION`, and `FADE_START` with actual values.

```powershell
ffmpeg -y `
  -i "INPUT.mp4" `
  -i "audio/bgm-01.mp3" `
  -filter_complex "[1:a]atrim=0:DURATION,asetpts=PTS-STARTPTS,afade=t=in:st=0:d=0.25,afade=t=out:st=FADE_START:d=0.5,aresample=48000[aout]" `
  -map 0:v:0 -map "[aout]" `
  -c:v copy -c:a aac -b:a 192k -ar 48000 -ac 2 `
  -shortest "OUTPUT_bgm.mp4"
```

If the audio is shorter than the video, add `-stream_loop -1` before the audio input.

## Future repository / 后续独立仓库

This pack is intentionally structured so it can later move to a separate `pic-motion-bgm-pack` repository. When that happens, update the main README and companion-pack index with the external repository URL.
