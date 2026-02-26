---
name: medium
description: Create, polish, and publish Medium-ready articles from rough drafts. Use when the user wants help with article structure, titles, formatting cleanup, topic selection, image/caption placement, or converting drafts to Medium-safe Markdown. Includes lint/fix scripts for common Medium rendering issues.
metadata:
  {
    "clawdbot":
      {
        "emoji": "✍️",
        "homepage": "https://medium.com",
        "requires": { "bins": ["python3"] },
      },
  }
---

# Medium Article Creator

Turn rough notes, Markdown, or extracted document text into a clean Medium-ready article.

## Quick Start

### Lint a draft

```bash
scripts/medium_lint.py /path/to/draft.md
```

### Auto-fix common issues

```bash
scripts/medium_fix.py /path/to/draft.md --in-place
```

### Publish-safe checks

- Ensure one H1 title only.
- Ensure flat bullet structure unless intentional hierarchy is needed.
- Ensure image references are Medium-safe (no local file paths, avoid SVG embeds in article body).
- Add up to 5 reader-interest topics.

## Core Capabilities

- Rewrite and tighten title/subtitle options.
- Normalize heading and paragraph spacing for Medium.
- Fix list issues (accidental nested bullets and spacing).
- Produce clean code-block formatting.
- Generate topic suggestions (max 5 topics).
- Convert problematic image links into upload placeholders.

## Medium-Safe Rules

- Do not leave local image links that point to local filesystem paths in final Markdown.
- Prefer uploaded PNG/JPG/WebP images in Medium editor.
- Keep captions as plain text directly under images.
- Do not assume authenticated Medium edit pages can be accessed programmatically.

## Usage Examples

```text
Clean this draft for Medium and give me 3 title options.
```

```text
Fix formatting and return a one-shot paste-ready markdown.
```

```text
Suggest 5 reader-interest topics for this LLM memory article.
```

```text
Replace broken local image paths with upload placeholders.
```

## Requirements

- `python3` available for helper scripts.
- If publishing to Medium, user must be logged in and paste/upload content manually unless they provide an authorized automation workflow.

## References

- [references/medium-publish-checklist.md](references/medium-publish-checklist.md)
- [references/topic-presets.md](references/topic-presets.md)
