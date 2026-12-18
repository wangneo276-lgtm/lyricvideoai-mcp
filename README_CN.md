# LyricVideo AI — 远程 MCP 服务与 Agent Skill

免密钥直连的 Streamable HTTP 远程 MCP 服务（`https://lyricvideoai.com/mcp`）与多端 Agent Skill，专为独立音乐人、伴奏制作人与 AI 音乐创作者打造。

## 在线工作台直达预设

- **[lyric video maker](https://lyricvideoai.com/)** — 免登录浏览器逐词打轴工作台，支持 50+ 语种人声同步、2x2 四模板实时同屏对比，免费导出无水印 720p/1080p MP4 与 `.LRC/.SRT/.VTT/.ASS` 字幕。
- **[Suno video maker](https://lyricvideoai.com/suno-lyric-video-maker)** — 支持粘贴提示词原歌词做序列强制对齐，上传专辑封面自动提取主题配色。
- **[Spotify Canvas maker](https://lyricvideoai.com/spotify-canvas-maker)** — `9:16` 竖屏 `1080x1920` 8 秒高潮无缝循环切片与 Web Audio FFT 频谱律动工作台。

## 远程 MCP 接入配置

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

## 支持与许可

- 联系邮箱：`support@lyricvideoai.com`
- 开源协议：MIT
