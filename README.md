# youtube-transcribe-skill

A Claude Code skill that extracts transcripts/subtitles from any YouTube video and saves them as a local text file.

## What it does

Give it a YouTube URL, get a clean transcript file with timestamps. That's it.

## How it works

Two extraction methods, tried in order:

1. **yt-dlp (fast)** - Downloads subtitles via CLI, converts VTT/SRT to plain text
2. **Browser automation (fallback)** - Opens the video in Chrome via MCP, clicks "Show transcript", scrapes the DOM

## Prerequisites

You need at least one of:

- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** - `brew install yt-dlp` or `pip install yt-dlp`
- **Chrome DevTools MCP** - configured in your Claude Code setup

## Install

### As a Claude Code skill

Drop the `SKILL.md` file into your Claude Code skills directory:

```
~/.claude/skills/youtube-transcribe-skill/SKILL.md
```

Or reference it in your Claude Code settings as a skill source.

### Via plugin

Add to your Claude Code settings:

```json
{
  "skills": [
    "github:abdik/youtube-transcribe-skill"
  ]
}
```

## Usage

In Claude Code, just say:

```
/youtube-transcribe-skill https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

Or naturally:

```
extract the transcript from https://youtu.be/dQw4w9WgXcQ
```

## Output

Saves a `<Video Title>.txt` file in your current directory:

```
0:00 Hey everyone welcome back
0:05 Today we're going to talk about
0:12 Let's dive right in
...
```

## Supported URL formats

- `youtube.com/watch?v=...`
- `youtu.be/...`
- `youtube.com/shorts/...`

## Supported languages

English, Chinese (Simplified & Traditional) by default. Auto-generated subtitles included.

## License

MIT
