# LyricVideo AI — Remote MCP Server & Agent Skill

Zero-auth Streamable HTTP MCP server (`https://lyricvideoai.com/mcp`) and multi-client Agent Skill for musicians, beatmakers, and AI song creators.

## Live Browser Studio Presets

- **[lyric video maker](https://lyricvideoai.com/)** — Free zero-login browser studio with automatic word-level timing across 50+ languages, 2x2 live template comparison, and watermark-free 720p/1080p MP4 + `.LRC/.SRT/.VTT/.ASS` exports.
- **[Suno video maker](https://lyricvideoai.com/suno-lyric-video-maker)** — Pre-expanded prompt lyrics forced alignment for AI-generated vocal tracks with custom cover art swatches.
- **[Spotify Canvas maker](https://lyricvideoai.com/spotify-canvas-maker)** — 9:16 vertical `1080x1920` 8-second chorus loop trimmer with reactive Web Audio FFT bass visuals and player safe-zone clearance.

## Remote MCP Endpoint

```json
{
  "mcpServers": {
    "lyricvideoai": {
      "type": "http",
      "url": "https://lyricvideoai.com/mcp"
    }
  }
}
```

## Read-Only Tools

| Tool | Purpose |
|---|---|
| `convert_synced_lyrics` | Convert & offset timed lyrics between `.LRC`, `.SRT`, `.VTT`, and karaoke sweep `.ASS` |
| `prepare_song_lyrics_for_sync` | Strip `[Verse]`/`[Chorus]` tags, analyze words/sec pacing, and build a studio deep link |
| `recommend_lyric_video_preset` | Return resolution, FPS, safe-zone, and template recommendations by release platform |

## Support & License

- Contact: `support@lyricvideoai.com`
- License: MIT
