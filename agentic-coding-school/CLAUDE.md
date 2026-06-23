# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

Source content for [Agentic Coding School](https://www.agenticcoding.school) — Ray's video-based Claude Code curriculum. Markdown scripts are the authoring layer; the live site is backed by a database managed via the **Agentic Coding School MCP** (`mcp__claude_ai_Agentic_Coding_School__*`).

There are no build, lint, or test commands. This is a content project.

Read **AGENTS.md** for the full content lifecycle, frontmatter schema, folder conventions, and MCP usage. Everything below is high-level context.

## Folder architecture

```
classes/<class-slug>/<NN-chapter>/<NN-slug>.md   ← canonical scripts (chaptered)
classes/<class-slug>/_drafts/                     ← scripts whose chapter isn't assigned yet
ideas/                                            ← upstream pipeline; everything here is status: "idea"
  ideas/<prospective-class>/                      ← future classes not yet in the database
corrections/                                      ← addenda to published videos; outside the pipeline
vsl/                                              ← sales copy
```

Active classes in the database: `loopy-ai`, `claude-code`, `context-engineering`, `prompt-engineering`, `advanced-techniques`, `codex`, `for-business`, `fundamental-techniques`, `workflows`.

Prospective classes (ideas/ only, not yet in DB): `skills`, `multi-agent-orchestration`, `spec-driven-development`, `code-review`, `agent-strategies`.

## Content lifecycle

`status` field drives the pipeline: `idea` → `scripted` → `filmed`. A `video_id` in frontmatter implies `filmed` — don't set `status: "filmed"` separately. See AGENTS.md for the deterministic classification rules.

## MCP tools

| Tool | Purpose |
|------|---------|
| `get_video(classSlug, videoTitle)` | Returns the live video record; `video_id` is the last path segment of the returned URL |
| `list_videos(chapterSlug)` | Returns primary videos for a chapter (secondary/borrowed videos are excluded) |
| `list_video_placements(videoId)` | Returns all placements (primary + secondary) for a video |

Always call `list_video_placements` before assuming a video isn't cross-listed.

## Key skills

- **class-scriptwriter** — voice and structure for new scripts
- **content-cascade** — propagate changes across related content
- **loopy-ai-class-review**, **loopy-ai-source-enrich**, **loopy-ai-stub-walk** — class-specific helpers

## Vault conventions (summary)

- No H1 titles; Obsidian uses filename / `aliases` frontmatter
- kebab-case all file and folder names
- No em dashes or en dashes in prose
- Images live in the vault-root `images/` folder; embed as `![[name.png]]`
- `[[wikilinks]]` for internal cross-references
