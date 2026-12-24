# Capabilities — Built to Make Anything

**Short version:** the current local proof is Blox block/toon. That is the first engine — not the limit. The studio is built style-agnostic and engine-agnostic so any brief can route to the right tool, local-first, with cloud only when it clearly wins and only with owner approval.

---

## What it can make (scope)

- **Anime fight scenes / edits** — beat-synced cuts, effects, captioning, TikTok pacing
- **Original animated shorts** — story, shot plan, narration, captions, final cut
- **Brand ads & spec spots** — product concepts, promos, motion design
- **UGC-style ads** — hooks, captions, short-form performance pacing
- **Product concepts** — cinematic product visuals, AI generation + edit
- **Cinematic / AI short films** — multi-shot stories, characters, atmosphere
- **3D / motion pieces** — Blender scenes, headless renders
- **Edits of existing footage** — trim, pace, effects, captions, platform cuts
- **Social content** — TikTok, YouTube Shorts, Instagram Reels, YouTube
- **Uploaded video → Blender animation** *(roadmap)* — send a clip, ask to animate it as closely as possible

---

## Engine / style matrix

| Engine or tool | Status | Styles / uses |
| --- | --- | --- |
| **Blox block/toon engine** | **LIVE** | Proven first engine; block/toon 3D look |
| **Headless Blender** | **LIVE in pipeline** | 3D scenes, frames, captions, encode/upload |
| **Toon Studio** | **BUILDING** — checks pass, wiring next | Anime/toon styles in the one-shot compiler |
| **ComfyUI** | **NEXT** | Image/video workflows, style control |
| **WAN** | **NEXT** | Video generation styles |
| **Z-Image** | **NEXT** | Image/style generation |
| **Higgsfield** | **NEXT** | Cinematic AI video, hero shots |
| **Frontier cloud models** | **LIVE (approval-gated)** | Styles/quality local can't reach yet; provider, quote, max cost shown before approval |
| **Local Qwen 35B/56B** | **LIVE** | Planning, prompts, writing, evaluation, 24/7 assistant |
| **Uploaded video → Blender** | **ROADMAP** | Match motion, camera, timing of a source clip |
| **Local + cloud hybrid split** | **ROADMAP** | Local base shots + cloud hero shots in one job |

**Built to expand:** new engines plug into the same pipeline — same queue, same approvals, same artifacts, same dashboard, same cost policy.

---

## Models I direct

**Frontier / agents**

- GPT-6.3 Astra — lead architect
- GPT-6.2 Astra
- GPT-6.2 Sol
- Claude Opus 5.6
- Claude Fable 5.2
- DeepSeek V4.1 Flash
- Codex
- Hermes
- Cloudroom

**Local / creative**

- Qwen 35B / 56B (llama.cpp, IQ4_XS)
- Ollama
- ComfyUI
- WAN
- Z-Image
- Higgsfield
- Blender
- Blox engine

**Hardware**

- NVIDIA RTX 4090 (24 GB)
- Intel i9-13900K
- 64 GB RAM
- 24/7 Ubuntu VPS
- Tailscale private network

---

## Workflow capabilities

| Capability | Status | Notes |
| --- | --- | --- |
| Prompt any idea from ChatGPT | **LIVE** | Custom tools: capabilities, create, estimate, submit, track, wait, retry, retrieve |
| Prompt from Telegram | **LIVE** | `/video`, `/jobs`, `/approve`, `/retry`; inline buttons |
| Automatic ideas, shot direction, shot plan, prompt pack | **LIVE** | Measured draft → prepared: **3.7s** |
| One-tap owner approval | **LIVE** | Shows title, length, shots, engine, cost |
| Local render at 0 credits | **LIVE** | Headless Blender on RTX 4090 |
| Queue, retry, recovery, alerts, dashboard | **LIVE** | Render failures return to approval with revision + error |
| Cloud cost guard | **LIVE** | Provider, model, live quote, `max_cost`; no spend without approval |
| 24/7 assistant + fallback | **LIVE** | Qwen 56B, 1M context, ~10s; small Ollama fallback on VPS |
| Automatic style/engine routing | **BUILDING** | Style graph + adapters |
| Local quality evaluator | **BUILDING** | Flags framing, consistency, audio, finish |
| Local + cloud mesh / hybrid split | **NEXT** | Still approval-first |
| Uploaded video → Blender animation | **NEXT** | One-to-one motion/camera/timing goal |
| Voice, music, sound design, thumbnails, platform versions | **ROADMAP** | Full production house |

---

## Measured proof

- **3 shots**, **9 seconds** narration, **15-second cut**
- **451 frames** rendered headless in Blender in **144s**
- Approval → complete: **~200s**
- Output: **5.48 MB** signed MP4, captions enabled, quality flags none
- Cost: **0 credits**
- Tests: **285** passing
- Local Qwen 56B: **1M-token native context**, **~10s** answers

---

## What I can do for a business

- **AI training & evaluation** — rubric scoring, ranking, A/B comparisons, written feedback
- **Prompt and shot systems** — style libraries, consistency, positive-description prompts, test-first workflow
- **AI content and video** — ads, promos, shorts, edits, original pieces
- **Creative direction** — ideas, hooks, pacing, story, shot selection, final cut
- **AI workflow setup** — ChatGPT/MCP tools, Telegram approvals, cost controls, queue/dashboard
- **Local AI operations** — RTX workstation, local models, VPS fallback, backups

**No hand-coding:** I design the direction and system, write the prompts, judge the output, and build with AI agents like Codex and Claude — always learning and testing. AI helped build it, but the idea, shaping and oversight are mine; directing the build is how I keep learning coding and the process, adapt fast and grow.
