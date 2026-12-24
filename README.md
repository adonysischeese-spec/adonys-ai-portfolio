# Adonys Gonzalez — AI Creative Producer & Studio Builder

**I make AI video people actually watch — and I'm building a studio that can make anything prompted.**

[Live portfolio](https://adonys-ai.cloudroom.page) · [Resume PDF](assets/Adonys_Gonzalez_Resume.pdf) · adonysg24@gmail.com · Miami, FL

> Built by brain + AI agents. I don't hand-code: I design the creative direction, write the prompts, direct the models, judge the output, and direct Codex/Claude to build and test the software.

## Why me — AI helped, but the vision and oversight are mine

**Yes, AI helped build it — but none of it would've been created or thought of without me.** I came up with the idea, shaped how it needed to be, made the creative and technical decisions, and oversaw every step from prompt to render to delivery.

Directing the build is also how I keep **learning more about coding and the whole process** — I test, question, iterate, and adapt quickly. That makes me a solid option to bring onto a team and keep around: I can use my capabilities right away, grow with the company, and keep growing myself.

---

## The big idea

The goal is not "one renderer that makes block-style videos." The goal is a **universal local-first AI production studio** that can make **anything you can describe** — an anime fight scene, a cinematic brand ad, a product spot, a UGC-style commercial, an original animated short, a 3D moment, or an edit of footage you already have.

**The Blox block/toon engine is the first proven proof — not the ceiling.** The studio is being built style-agnostic, engine-agnostic and format-agnostic:

> Prompt anything → AI proposes the best ideas and shot directions → builds the script, shot plan and prompt pack → renders local-first on my RTX 4090 → recommends cloud only when cloud truly wins → I approve every credit → finished, platform-ready video comes back to ChatGPT and Telegram.

Local-first is the default. Cloud is the accelerator and fallback. **Nothing spends without my approval.**

---

## What's live now (proven, not a mockup)

| Area | Status | Proof |
| --- | --- | --- |
| Prompt from ChatGPT / Telegram | **Live** | Custom ChatGPT tools + Telegram bot create, estimate, submit, track, retry and retrieve jobs |
| Automatic planning | **Live** | One idea becomes ideas, shot direction, shot plan and prompt pack |
| One-tap owner approval | **Live** | Telegram card shows title, length, shots, engine, cost; **Approve & render**, cancel, retry, details, jobs |
| Local-first rendering | **Live** | RTX 4090 + headless Blender on my PC; local renders cost **0 credits** |
| Cloud cost policy | **Live** | Recommend cloud only when it clearly helps; show provider, model, live quote and max cost; never spend or auto-retry paid calls without approval |
| 24/7 remote control | **Live** | Ubuntu VPS control room + outbound PC worker over Tailscale; queue holds jobs if PC is off |
| Retry / recovery / ops | **Live** | Auto-requeue prepare failures, render failures return to approval with exact revision + error, stale lease recovery, alerts, dashboard, audit trail |
| Local brain + fallback | **Live** | Qwen 56B on llama.cpp (RTX 4090, 1M-token native context, ~10s answers, web search/tools); small Ollama fallback on VPS when PC is off |
| Tested and verified | **Live** | **285 tests** across queue, approvals, retries, dashboard and the live loop |
| Measured run | **Proven** | 3 shots, 9s narration, **451 frames**, **~200s**, **5.48 MB** signed MP4, captions enabled, quality flags none, **0 credits** |

---

## Architecture at a glance

```mermaid
flowchart LR
    U[Idea / brief] --> C[ChatGPT tools or Telegram bot]
    C --> V[VPS control room<br/>queue · approvals · dashboard · artifacts]
    V --> A{Owner approval<br/>one tap · cost shown}
    A -->|local job| P[Outbound PC worker<br/>Tailscale]
    P --> G[RTX 4090 · headless Blender]
    G --> O[Render · captions · encode · upload]
    O --> V
    V --> D[Finished MP4 back to<br/>Telegram + ChatGPT]
    A -->|cloud recommended<br/>only when it clearly wins| Q[Provider + model + live quote + max cost]
    Q --> A
    L[Local Qwen 56B<br/>planning · prompts · QA] --> C
```

### Components

- **ChatGPT / MCP layer** — custom tools: list capabilities, create/estimate drafts, submit, track, wait, retry, retrieve artifacts; rate limits with `Retry-After`, tenant isolation, key rotation, Bearer auth.
- **Telegram hub** — owner-only allowlist, `/video`, `/jobs`, `/approve`, `/retry`, alerts, one-tap inline buttons, artifact delivery.
- **VPS control room** — 24/7 queue, job states, approvals, audit trail, dashboard, signed artifact links, API; holds work when the PC is off.
- **PC worker** — outbound connection over Tailscale, picks up local jobs, runs headless Blender on the RTX 4090 (no window opens on the desktop), reports progress.
- **Local brain** — Qwen 35B/56B on llama.cpp + Ollama fallback; writing, planning, prompt packs, evaluation and personal assistant work.
- **Cost guard** — owner-approval credit gate; paid calls are quoted and approved; local is preferred at 0 credits.

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## The pipeline, measured

1. **Draft → prepared:** **3.7s** — idea becomes script, shot plan, style, prompt pack.
2. **Owner approval:** Telegram card with title, shots, engine, cost; idempotent one-tap approval.
3. **Render:** **451 frames** rendered headless in Blender on the RTX 4090 in **144s**.
4. **Finish:** voice, compile, encode, captions, upload — approval → complete in **~200s**.
5. **Delivery:** **5.48 MB** signed MP4 returned to Telegram and ChatGPT; quality flags none; **0 credits**.

---

## The bigger picture — roadmap

| Phase | Status | What it delivers |
| --- | --- | --- |
| **1. Universal studio core** | **Live** | Prompt anything → ideas/shot direction → shot plan/prompt pack → approval → local render → delivery; remote control; cost policy; retries; tests |
| **2. Style-agnostic local engines** | **Building now** | Wire Toon Studio into the one-shot compiler; adapters for Blender, ComfyUI, WAN, Z-Image, Higgsfield; automatic style/engine choice |
| **3. Smarter creative direction** | **Building now** | Multiple concept options, strongest shot direction, hook/pacing checks, reusable prompt libraries, character/style consistency |
| **4. Local quality loop** | **Building now** | AI evaluator scores framing, consistency, audio, captions and finish before a job is called done |
| **5. Upload → Blender animation** | **Next** | Send a video, say "animate this" — mirror motion, camera angle and timing as closely as possible |
| **6. Local + cloud mesh** | **Next** | Local tries first; local recommends cloud or another engine only when it truly wins; automatic hybrid split (local base shots + cloud hero shots); approval always |
| **7. Full production house** | **Roadmap** | Multi-shot stories, voice, music, sound design, thumbnails, platform versions (TikTok / Shorts / Reels / YouTube), team dashboard/API |

**The long-term vision:** one studio, any style, any brief, any platform. I bring the brain — creative direction, prompt systems, taste, model evaluation and quality judgment. AI agents build the software. The local GPU is the engine. Cloud is the accelerator. **The owner approves every credit.**

Full detail: [docs/ROADMAP.md](docs/ROADMAP.md)

---

## Built to make anything

The current local proof is **Blox block/toon** — a first engine, not the limit. The studio is designed to route each brief to the right engine/style:

| Engine / tool | Status | What it unlocks |
| --- | --- | --- |
| **Blox block/toon** | **Live** | First proven local engine; block/toon 3D look |
| **Headless Blender** | **Live in pipeline** | Frame rendering, 3D scenes, captions, encode/upload |
| **Toon Studio** | **Checks pass, wiring next** | Toon/anime style engine for the one-shot compiler |
| **ComfyUI / WAN / Z-Image / Higgsfield** | **Adapters next** | Anime, cinematic, image/video generation, hero shots and finish |
| **Frontier cloud video** | **Approval-gated** | Styles or quality local can't reach yet; always quoted and owner-approved |
| **Local Qwen 35B/56B** | **Live** | Planning, prompt packs, writing, evaluation, 24/7 assistant |
| **Uploaded video → Blender** | **Roadmap** | Take a clip and animate/match it as closely as possible |
| **Local + cloud hybrid split** | **Roadmap** | Best quality/cost mix per shot, still approval-first |

**Formats in scope:** anime fight scenes, original animated shorts, brand ads and spec spots, product concepts, UGC-style ads, promos, edits, 3D, social posts, platform cuts.

More detail: [docs/CAPABILITIES.md](docs/CAPABILITIES.md)

---

## Operating rules

- **Local-first.** Prefer high-quality local PC GPU renders at **0 credits**.
- **Cloud only when it clearly wins.** Recommend cloud only when it improves quality, speed or professional finish — or local cannot do the style.
- **Full cost transparency.** Show provider, model, live quote and `max_cost` before asking.
- **No silent spending.** Never spend cloud credits or auto-retry paid calls without explicit owner approval.
- **High-quality local.** Better local outputs beat cheap cloud shortcuts.
- **Local + cloud mesh.** Local hands off to cloud/other engines when needed, and the split can be automatic — but approval stays human.
- **Background by default.** Headless renders; progress in Telegram, ChatGPT and dashboard.
- **Verified outputs.** Retries, stale-lease recovery, quality checks, audit trail, signed artifacts.

---

## What I bring — the brain

- **Creative direction & taste** — ideas, hooks, pacing, shot selection, story, what looks good and what gets cut.
- **Prompt & shot systems** — style/persona libraries, consistent characters, positive-description prompts, cheap low-res tests before full quality.
- **AI training & model evaluation** — rubric scoring, ranking outputs, A/B model comparisons, content-filter/style testing, clear written feedback.
- **AI workflow design** — ChatGPT/MCP tools, Telegram UX, one-tap approvals, cost controls, retries, alerts, dashboards.
- **Model routing** — frontier and local models assigned by cost/capability; results always verified.
- **Build with AI agents** — I direct Codex and Claude to write and test the code; I don't hand-code. Overseeing the build is how I learn the code and the process every day.
- **Adaptability & growth** — quick learner, comfortable testing and iterating; I want to grow with the company and with myself.

---

## Models and tools I direct

**Frontier & agent models:** GPT-6.3 Astra (lead architect) · GPT-6.2 Astra · GPT-6.2 Sol · Claude Opus 5.6 · Claude Fable 5.2 · DeepSeek V4.1 Flash · Codex · Hermes · Cloudroom

**Local & creative:** Qwen 35B/56B (llama.cpp IQ4_XS) · Ollama · ComfyUI · WAN · Z-Image · Higgsfield · Blender · Blox engine

**Hardware:** RTX 4090 (24 GB) · Intel i9-13900K · 64 GB RAM · 24/7 Ubuntu VPS · Tailscale

More detail: [docs/PROGRESS.md](docs/PROGRESS.md)

---

## Reference cuts

External reference videos on the original creators' accounts — brand spec spots, anime edits and AI shorts I helped finish:

- **Levi Fight Edit** — 23.9M views, anime edit / effects / beat sync — [TikTok](https://www.tiktok.com/@sasukedits1234/video/7690497482677095687)
- **ARC'TERYX AI Concept** — 837K views, Kling AI + shot direction + edit — [TikTok](https://www.tiktok.com/@kuchvisuals/video/7585604828819148054)
- **BACK TO ME** — 3.1M views, AI short film edit/assembly — [TikTok](https://www.tiktok.com/@velia.labsx/video/7708448805351476513)
- **Uber Spec Spot** — 5.0M views, motion design/edit — [TikTok](https://www.tiktok.com/@bymike0404/video/7626041677869763870)
- **Giyu vs Akaza Edit** — 11.5M views, anime edit/effects — [TikTok](https://www.tiktok.com/@xmvatl/video/7627145485488278815)

---

## Repo map

- [index.html](index.html) — live portfolio page
- [docs/ROADMAP.md](docs/ROADMAP.md) — full roadmap, bigger picture, phases and success metrics
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — system components, flow, states, security, cost policy
- [docs/CAPABILITIES.md](docs/CAPABILITIES.md) — capabilities, engines, styles, formats, status
- [docs/PROGRESS.md](docs/PROGRESS.md) — progress log, milestones and measured results
- [assets/Adonys_Gonzalez_Resume.pdf](assets/Adonys_Gonzalez_Resume.pdf) — current resume
- [assets/ref_levi.mp4](assets/ref_levi.mp4) · [assets/ref_arc.mp4](assets/ref_arc.mp4) — reference clips

---

## About Adonys

25, born and raised in Miami. I learn by doing, test everything myself, and would rather show you a working system than talk about one. I make AI video people actually watch — millions of views on TikTok, paid commissions, anime fight-scene edits, ads and short-form video — and I'm building the studio that can make anything prompted.

**Contact:** adonysg24@gmail.com · 786-583-5107 · [adonys-ai.cloudroom.page](https://adonys-ai.cloudroom.page)
