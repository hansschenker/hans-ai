---
tags: [projects, overview]
date: 2026-06-23
---

## agentic-coding-school

Source content for Ray's [Agentic Coding School](https://www.agenticcoding.school) — a comprehensive Claude Code mastery curriculum delivered as video scripts. The repo is the authoring layer; the live site reads from a database managed via the Agentic Coding School MCP.

Content is organized as `classes/<class-slug>/<NN-chapter>/<NN-slug>.md` with a three-stage pipeline: `idea` → `scripted` → `filmed` (signalled by `video_id` in frontmatter). Nine classes are active in the database (`loopy-ai`, `claude-code`, `context-engineering`, `prompt-engineering`, `advanced-techniques`, `codex`, `for-business`, `fundamental-techniques`, `workflows`), with five prospective classes living under `ideas/` pending greenlight.

---

## inbox-sweep

A Codex-native email triage app that pulls Gmail inbox items, renders them as AI-summarized cards with reply suggestions, and lets Ray draft responses locally before sending through Gmail. Validated end-to-end on 2026-06-12.

Node.js/Express on port 4177. State lives in five JSON files: `cards.json` (queue + history), `drafts.json`, `sent-replies.json` (learning corpus), `reply-style.json` (Ray's voice profile — concise, warm, concrete, closed with "Best, Ray"), and `events.jsonl` (append-only audit log). The app stages drafts for review; it does not auto-send or auto-archive.

---

## slides

A library of self-contained HTML presentation decks built with a custom slide engine and rough.js for hand-sketched SVG diagrams. No build step — each file is a single portable HTML with embedded CSS, speaker notes, and keyboard navigation.

Seven decks covering internal deep-dives, class sessions, and workflow pickers. Dark theme with a rough/sketched aesthetic using Excalifont or Inter. Topics include DEX insight picking, fork workflows, HTML effectiveness, slash-goal flows, and session recaps.

---

## tokyo-sharehouses

A data scraping and mapping pipeline for discovering affordable shared housing in Tokyo. Crawls X-House listings via a reverse-engineered paginated API, geocodes addresses through Japan's free GSI service, and renders a self-contained Leaflet HTML map with live filters.

Three Python scripts: `scrape.py`, `fix_rent.py`, and `make_map.py`. Output is `listings.json` (~150 geolocated properties) and an interactive map with rent slider, station proximity, campaign flags (no deposit / no key money), gender, age, and room type filters. Rent tiers are colour-coded; median ~¥60–70k, range ¥35k–150k+.

---

## todos.md

Single holding-area task: set up an SEO system (linked to the `TheCraigHewitt/seomachine` GitHub repo). No date or priority set — a sometime initiative.
