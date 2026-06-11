---
name: "nima-wechat-draft-publisher"
description: "Write NimaTech-style WeChat Official Account articles as local Markdown, generate a horizontal cover and inline illustrations with the existing Codex imagegen skill, insert images, confirm with the user, then save the full article to the WeChat draft box. Use for 写公众号文章并放入微信草稿箱, 生成文章配图并发布公众号草稿, NimaTech文章到微信草稿箱."
metadata:
  short-description: "NimaTech article to WeChat draft with images"
---

# Nima WeChat Draft Publisher

Use this skill to take a topic or source material all the way to a WeChat Official Account draft:

1. Write a NimaTech-style Markdown article.
2. Generate a horizontal cover and inline illustrations with the existing Codex `$imagegen` skill.
3. Insert the images into Markdown.
4. Ask the user to confirm the article, images, account, method, and theme.
5. After confirmation only, upload the article to the WeChat draft box.

This skill is standalone for writing and WeChat publishing. It bundles its own WeChat scripts and writing references. It intentionally uses, but does not copy or modify, the original Codex image generation skill at `/Users/chunima/.codex/skills/imagegen`.

## Required References

- For writing style and article types, read `references/writing-guide.md` when drafting or revising an article.
- For WeChat publishing details, read `references/wechat/article-posting.md` when troubleshooting upload, metadata, images, themes, or browser/API mode.
- For first-time WeChat setup, read `references/wechat/config/first-time-setup.md`.
- For image generation CLI details, read `/Users/chunima/.codex/skills/imagegen/SKILL.md` and `/Users/chunima/.codex/skills/imagegen/references/cli.md` if command flags are unclear.

## Runtime Paths

Resolve this skill directory as `{skillDir}`. The WeChat scripts live in `{skillDir}/scripts`.

Resolve image generation as:

```bash
export IMAGE_GEN="/Users/chunima/.codex/skills/imagegen/scripts/image_gen.py"
```

Use the bundled WeChat scripts with a Bun-compatible runtime:

```bash
if command -v bun >/dev/null 2>&1; then BUN_X="bun"; else BUN_X="npx -y bun"; fi
```

## Article And Asset Output

Write all generated article artifacts under the current project:

```text
post-to-wechat/yyyy-MM-dd/
  slug.md
  imgs/
    cover.png
    illustration-1.png
    illustration-2.png
    illustration-3.png
```

Use a concise English slug derived from the topic. Do not create Feishu docs for this workflow.

## Writing Workflow

1. Determine the article type: front-line news, technology insight, tutorial, philosophical reflection, or product release.
2. Draft the article in Markdown using NimaTech style: strong hook, short paragraphs, clear sections, useful tables/callouts, memorable lines, and the standard contact ending from the writing guide.
3. Add frontmatter:

```markdown
---
title: "Article Title"
author: "NimaTech"
summary: "120 characters or less, suitable for WeChat digest."
cover: "imgs/cover.png"
---
```

4. Keep the Markdown as the source of truth. The publishing script will render it for WeChat.

## Image Generation Workflow

Generate images after the Markdown draft is complete, so prompts come from the article content.

- Cover:
  - Path: `imgs/cover.png`
  - Size: `1536x1024`
  - Use case: usually `stylized-concept`, sometimes `ui-mockup` or `infographic-diagram`
  - Constraints: horizontal composition, no text unless explicitly requested, no logos, no watermark, central-safe visual focus
- Inline illustrations:
  - Default count: 3
  - Use 2 for short articles, 4 for long or highly structured tutorials
  - Paths: `imgs/illustration-1.png`, `imgs/illustration-2.png`, etc.
  - Place each image after the most relevant major section.
  - Prefer text-free conceptual or diagrammatic visuals; avoid generated Chinese text unless the user explicitly requests exact text.

Generate with the original imagegen CLI, for example:

```bash
uv run --with openai --with pillow python "$IMAGE_GEN" generate \
  --prompt "<structured prompt>" \
  --use-case "stylized-concept" \
  --composition "horizontal 3:2 cover, central-safe, polished editorial composition" \
  --constraints "no text, no logos, no watermark" \
  --size 1536x1024 \
  --quality auto \
  --out "post-to-wechat/yyyy-MM-dd/imgs/cover.png" \
  --force
```

For several inline images, create a temporary JSONL under `tmp/imagegen/`, run `generate-batch`, then delete the JSONL. Keep final output paths under the article `imgs/` directory.

If `OPENAI_API_KEY` is missing, stop before image generation and tell the user to set it locally. Never ask the user to paste the key in chat.

## Markdown Image Insertion

After generating images:

- Keep `cover: "imgs/cover.png"` in frontmatter.
- Insert inline illustrations as relative Markdown image links:

```markdown
![配图说明](imgs/illustration-1.png)
```

- Put images after relevant sections, not all at the top.
- Do not insert the cover image into the body unless the user asks for it.

## Confirmation Gate

Uploading to WeChat is an external side effect. Always ask the user to confirm before running any publishing command.

Before asking, report:

- Markdown file path
- Title and summary
- Cover and inline image paths
- WeChat account alias/name if resolved
- Publishing method: API preferred, browser fallback
- Theme and color
- Target: save to WeChat draft box, not mass-send

Proceed only after the user clearly confirms.

## Publishing Workflow

Load config from these paths in priority order:

1. `.baoyu-skills/nima-wechat-draft-publisher/EXTEND.md`
2. `$XDG_CONFIG_HOME/baoyu-skills/nima-wechat-draft-publisher/EXTEND.md`
3. `~/.baoyu-skills/nima-wechat-draft-publisher/EXTEND.md`
4. Existing baoyu fallback paths for compatibility

Preferred API command:

```bash
$BUN_X "{skillDir}/scripts/wechat-api.ts" "post-to-wechat/yyyy-MM-dd/slug.md" \
  --theme default \
  --cover "post-to-wechat/yyyy-MM-dd/imgs/cover.png"
```

Use `--account <alias>`, `--color <name|hex>`, `--author <name>`, or `--summary <text>` when resolved from user input or config.

Browser fallback:

```bash
$BUN_X "{skillDir}/scripts/wechat-article.ts" \
  --markdown "post-to-wechat/yyyy-MM-dd/slug.md" \
  --theme default
```

For API mode, the cover becomes the WeChat draft thumbnail and inline images are uploaded and replaced in the rendered article. Browser mode is slower and may require Chrome login/session permissions.

## Validation

For a dry publishing check that does not upload:

```bash
$BUN_X "{skillDir}/scripts/wechat-api.ts" "post-to-wechat/yyyy-MM-dd/slug.md" \
  --theme default \
  --cover "post-to-wechat/yyyy-MM-dd/imgs/cover.png" \
  --dry-run
```

For imagegen dry-run:

```bash
python "/Users/chunima/.codex/skills/imagegen/scripts/image_gen.py" generate \
  --prompt "Test cover" \
  --size 1536x1024 \
  --dry-run
```

Do not skip the confirmation gate even if dry-runs pass.
