# Adonys Gonzalez — AI Trainer & Creative Producer

**Live:** https://adonys-ai.cloudroom.page · **Repo:** https://github.com/adonysischeese-spec/adonys-ai-portfolio

**Hero positioning:** AI video people actually watch — millions of TikTok views, paid commissions, anime fight-scene edits, ads and short-form video. The local-first studio is the engine behind the work, not the headline.

Portfolio and case studies for Adonys Gonzalez: prompt systems, AI training & evaluation, AI video production, and a ChatGPT + Telegram controlled AI production studio.

**Live portfolio:** host with `room-cli deploy /code/portfolio --name adonys-ai` (see below)  
**Contact:** adonysg24@gmail.com · 786-583-5107 · Miami, FL  
**Resume:** [assets/Adonys_Gonzalez_Resume.pdf](assets/Adonys_Gonzalez_Resume.pdf)

---

## What is in this repo

This is a presentation-first portfolio — no app code to maintain.

- `index.html` — one-page portfolio site
- `assets/ref_levi.mp4` + `ref_levi_poster.jpg` — reference cut: Levi anime edit (23.9M views)
- `assets/ref_arc.mp4` + `ref_arc_poster.jpg` — reference cut: ARC'TERYX AI concept (837K views)
- `assets/Adonys_Gonzalez_Resume.pdf` — current resume
- `README.md` — this overview

---

## Featured work

### 1. AJ Studios — Universal AI Production Studio

A local-first AI content studio that turns a one-line brief into finished animation, edits, ads and social posts.

**Pipeline:** prompt any idea (ChatGPT or Telegram) → automatic ideas, shot direction, shot plan and prompt pack → local GPU render → owner approval → final edit/delivery.

**Local-first policy (live in capabilities + MCP instructions):**
- Prefer high-quality local PC GPU renders at 0 credits.
- Recommend cloud only when it clearly improves quality, speed or professional finish — or local cannot do the style.
- Show provider, model, live quote and `max_cost` before asking for approval.
- Never spend cloud credits or auto-retry paid calls without explicit owner approval.

**Remote control loop (live, proven):**
- **ChatGPT** connects through custom tools (MCP) to create, estimate, submit, track, retry and retrieve jobs.
- **Telegram** sends one-tap approval cards (`✅ Approve & render`) plus status, retry and delivery messages.
- **VPS control room** runs on an Ubuntu VPS; a PC worker connects outbound over Tailscale.
- **RTX 4090** renders locally; Blender runs **headless in the background** with no window. Local renders cost 0 credits.
- **Measured live demo:** draft → prepared 3.7s; approval → complete ~200s (voice 21s, compile 9s, Blender 451 frames 144s, encode/decode/upload 17s); 9s narration, 3 shots, 5.48 MB signed MP4, captions enabled, quality flags none.
- **Telegram:** one-tap Approve & render / Cancel / Details / Jobs / Retry; `/video`, `/jobs`, `/approve`, `/retry`, allowed users only; alerts and status.
- **Power:** PC stays awake on AC; display sleeps after 10 minutes; VPS queue holds jobs if PC is off; chat falls back to VPS Ollama.

**Creative system:**
- Positive-description prompts that avoid content-filter rejections.
- Character and style consistency rules.
- Cheap low-res test render before full quality.
- Hardware: RTX 4090 (24 GB) · i9-13900K · 64 GB RAM.

**Models used across work:**
- Frontier/agent: GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, Claude Opus 5.6, Claude Fable 5.2, DeepSeek V4.1 Flash, Codex, Hermes, Cloudroom.
- Local/creative: Qwen 35B/56B (llama.cpp, Ollama), ComfyUI, WAN, Z-Image, Higgsfield, Blender.

### 2. Personal AI Lab — 24/7 Personal AI Assistant

- Local 56B-parameter Qwen model on llama.cpp, RTX 4090 + i9-13900K, 1M-token native context.
- Answers in ~10 seconds with web search and tools.
- Reachable from an Ubuntu VPS over Tailscale.
- Automatic fallback to a small Ollama model on the VPS when the PC is off.
- Telegram hub: allowlisted users, persona routing, web search, alerts, `/video`, `/jobs`, approvals.
- Tuned prompts and tool permissions; compared frontier and local models head-to-head.
- Ordered startup chain, nightly backups, owner-approval credit gate.

### 3. Creative results

- Anime fight-scene videos and short-form edits with **millions of views on TikTok**, including paid commission requests.
- Universal style: animation, edits, ads, promos, social content.

### Current scope (honest)

- Local render engine: Blox block/toon 3D style only.
- Toon Studio: engine checks pass, not yet wired into the one-shot video compiler.
- Cloud/Higgsfield: tracked with provider, model, live quote and `max_cost`; paid execution waits for owner approval.
- Hybrid local/cloud split rendering and uploaded-video-to-Blender animation are roadmap.

### 4. AI Training & Evaluation

- Prompt design, rubric scoring, ranking responses, A/B model comparisons.
- Style and content-filter testing; clear written feedback.
- Positive-description prompt libraries, persona prompts, lead-model + worker pipelines.

---

## What Adonys does vs. what AI agents built

Adonys directs the creative and product decisions, writes and evaluates prompts, designs the workflow/approval experience, tests outputs, and uses AI coding agents (Codex, Claude) to build the technical pieces. He does not hand-code.

---

## Deploy

```bash
room-cli deploy /code/portfolio --name adonys-ai --public
```

## Local preview

Open `index.html` in any browser.
