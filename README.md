# Nima WeChat Draft Publisher

A Codex skill for preparing NimaTech-style Markdown articles, generating cover
and inline images, and saving complete articles to the WeChat Official Account
draft box.

## Features

- Writes or adapts Markdown articles for WeChat
- Generates a horizontal cover and inline illustrations
- Renders Markdown with WeChat-friendly themes
- Uploads inline images and cover images through the WeChat API
- Supports browser-based publishing as a fallback
- Supports multiple WeChat Official Account profiles

## Install

Place this repository at:

```text
~/.codex/skills/nima-wechat-draft-publisher
```

Install the script dependencies:

```bash
cd ~/.codex/skills/nima-wechat-draft-publisher/scripts
bun install
```

## Configuration

Credentials and publishing preferences must remain outside this repository.
Follow the setup guide:

```text
references/wechat/config/first-time-setup.md
```

The skill loads preferences from `.baoyu-skills/.../EXTEND.md` or the matching
user-level configuration directory. Never commit WeChat AppID/AppSecret values.

## Publish Through The API

```bash
bun scripts/wechat-api.ts path/to/article.md \
  --theme default \
  --cover path/to/cover.png
```

Validate without uploading:

```bash
bun scripts/wechat-api.ts path/to/article.md \
  --theme default \
  --cover path/to/cover.png \
  --dry-run
```

## Browser Fallback

```bash
bun scripts/wechat-article.ts \
  --markdown path/to/article.md \
  --theme default
```

See [SKILL.md](SKILL.md) for the complete Codex workflow.
