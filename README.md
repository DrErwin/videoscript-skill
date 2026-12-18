# VideoScript Agent Skill

Turn any public **YouTube**, **Apple Podcasts**, **Spotify** (public episodes), **Bilibili** (including captionless videos), or **Xiaoyuzhou (小宇宙)** URL into a clean, timestamped `[MM:SS]` Markdown transcript directly from your AI coding agent (Claude Code, Cursor, Codex, Trae) using your own [VideoScript](https://videoscript.uk/) account.

> **中文简介**：在 Claude Code、Cursor、Codex、Trae 等 AI Agent 中，一键将公开的 **小宇宙播客单集、B 站无字幕视频、Spotify 公开播客、Apple Podcasts 播客、YouTube 视频** 链接转为带 `[MM:SS]` 时间轴的干净 Markdown 逐字稿，直接用于总结、笔记与 Obsidian / NotebookLM 知识库整理。

## Supported Platforms / 支持平台

- **YouTube** — public videos, including talks without manual captions ([YouTube to Markdown](https://videoscript.uk/youtube-to-markdown/))
- **Xiaoyuzhou (小宇宙)** — 小宇宙公开单集转文字与时间轴 Markdown ([小宇宙播客转文字](https://videoscript.uk/zh/xiaoyuzhou-transcript/) · [English guide](https://videoscript.uk/xiaoyuzhou-transcript/))
- **Bilibili (B 站)** — B 站公开单视频（含无字幕长视频与公开课）提取逐字稿 ([B 站无字幕转逐字稿](https://videoscript.uk/zh/bilibili-transcript/) · [English guide](https://videoscript.uk/bilibili-transcript/))
- **Spotify Podcasts** — public podcast episodes transcribed with timestamps ([Spotify podcast transcript](https://videoscript.uk/spotify-podcast-transcript/))
- **Apple Podcasts** — public episodes without the 200-word copy cap ([Apple Podcasts transcript](https://videoscript.uk/apple-podcasts-transcript/))

## Install / 安装方式

Install the Agent Skill:

```bash
npx skills add DrErwin/videoscript-skill
```

Then install the CLI once per machine and sign in **yourself**:

```bash
npm install -g videoscript
videoscript auth login --token <your API key>
```

Create an API key at [videoscript.uk](https://videoscript.uk/) (`Account → API`) and verify your setup with `videoscript auth status`. The agent never asks for, stores, or echoes your key.

## Pricing & Free Trial / 试用与计费

- **No-signup preview**: paste any supported link on [videoscript.uk](https://videoscript.uk/) to preview the first 10 minutes free.
- **Free starter quota**: new accounts start with **90 free minutes** shared across the web app, REST API, CLI, and Agent Skill.
- **Pay-as-you-go**: minute packs never expire, and 30-day passes do not auto-renew. Full pricing: [videoscript.uk/pricing/](https://videoscript.uk/pricing/).

## What This Repository Contains

| File | Purpose |
|---|---|
| `SKILL.md` | The instructions an agent reads first |
| `reference/cli.md` | Command reference and `--json` output shapes |
| `reference/errors.md` | Error codes, exit codes, and what an agent should do |

No HTTP code, no authentication logic, and no tokens live in this skill. The `videoscript` CLI owns the mechanics, and the VideoScript service enforces scopes, budgets, and public-content rules.

## Links

- Web app: https://videoscript.uk/
- Developer & API docs: https://videoscript.uk/developers/
- Machine-readable docs (`llms.txt`): https://videoscript.uk/llms.txt
