# Roadmap — The Bigger Picture

**Goal:** a universal local-first AI production studio that can make **anything prompted** — any style, any format, any platform — with local renders first, cloud only when it truly wins, and owner approval on every credit.

**Current proof:** the Blox block/toon engine is the **first proven proof, not the ceiling**. It proves the full loop works end to end. The studio around it is already style-agnostic and engine-agnostic: the next engines, styles, formats and cloud handoffs plug into the same pipeline.

---

## The finished experience

> I give the studio an idea — from ChatGPT, Telegram or the dashboard.
> It proposes several strong ideas, picks the best shot directions, writes the plan and prompt pack, chooses the right engine/style, renders local-first on my RTX 4090, and shows me a one-tap approval card.
> If local can't do a style, or cloud clearly improves quality/speed/finish, it recommends cloud with provider, model, live quote and max cost — and waits for my approval.
> A finished, platform-ready video comes back to Telegram and ChatGPT. Local base shots and cloud hero shots can be meshed automatically. Nothing spends without me.

**One line:** *Prompt anything → best ideas + shot directions → full production plan → local-first render → owner-approved cloud only when it wins → finished video.*

---

## Principles

1. **Local-first.** High-quality PC GPU renders are the default and cost **0 credits**.
2. **Cloud only when it clearly wins.** Recommend cloud only when it improves quality, speed or professional finish — or local cannot do the style.
3. **Approval-first.** Any cloud credit spend requires my explicit sign-off. Never auto-spend or auto-retry paid calls.
4. **Full transparency.** Show provider, model, live quote and `max_cost` before asking.
5. **Style-agnostic.** The studio is built to make anything, not one look.
6. **Local + cloud mesh.** Local and cloud work together wherever they can; local hands off when it can't do something.
7. **Headless by default.** Renders happen in the background on my PC; progress shows in Telegram, ChatGPT and the dashboard.
8. **Verified outputs.** Quality checks, retries, stale-lease recovery, audit trail, signed artifacts.
9. **My brain directs; AI agents build.** Creative direction, prompts, model evaluation and taste are mine. Codex/Claude write and test the code.

---

## Status legend

- **LIVE** — working and proven end to end.
- **BUILDING** — in active development / next wiring step.
- **NEXT** — designed, queued after the current build.
- **ROADMAP** — target capability in the bigger picture.

---

## Phase 1 — Universal studio core (LIVE)

**Outcome:** any idea can run through one loop from ChatGPT or Telegram to a finished MP4.

- [x] Prompt any idea from ChatGPT or Telegram
- [x] Automatic ideas, shot direction, shot plan and prompt pack
- [x] Draft → prepared in **3.7s**
- [x] One-tap Telegram approval with title, length, shots, engine, cost
- [x] Owner-only allowlist, inline buttons: approve & render / cancel / details / jobs / retry
- [x] VPS control room + outbound PC worker over Tailscale
- [x] Headless Blender render on RTX 4090 — **451 frames in 144s**
- [x] Approval → complete in **~200s**; signed **5.48 MB MP4**; captions; quality flags none; **0 credits**
- [x] ChatGPT can create, estimate, submit, track, wait, retry and retrieve artifacts
- [x] Queue visibility, retry/recovery, alerts, dashboard, audit trail
- [x] Local-first / cloud-approval policy live in capabilities + MCP instructions
- [x] 56B local Qwen assistant: 1M-token context, ~10s answers, web search/tools, Ollama fallback on VPS
- [x] **285 tests** passing across queue, approvals, retries, dashboard and live loop

**Why it matters:** the plumbing is proven. New engines, styles and cloud handoffs do not need a new studio — they plug into this loop.

---

## Phase 2 — Style-agnostic local engines (BUILDING)

**Outcome:** each brief automatically routes to the best local engine/style — not just block/toon.

- [ ] Wire **Toon Studio** into the one-shot video compiler (engine checks already pass)
- [ ] Connect adapters: **Blender**, **ComfyUI**, **WAN**, **Z-Image**, **Higgsfield**
- [ ] **Style graph:** brief → style/engine choice (block/toon, anime, toon, cinematic, product, 3D, realistic, social)
- [ ] Higher-quality local rendering paths; cheap low-res tests before full-quality finals
- [ ] Per-style prompt and negative/positive prompt libraries
- [ ] Better character and style consistency across shots
- [ ] Automatic engine fallback if one local engine fails or isn't suited
- [ ] Expose engine, style and quality options through ChatGPT tools, Telegram and dashboard

**Goal:** the local studio can make anime, cinematic shorts, product concepts, ads, 3D moments, edits and any other style that can be prompted.

---

## Phase 3 — Smarter creative direction (BUILDING)

**Outcome:** the studio doesn't just execute a prompt — it makes the idea better before rendering.

- [ ] Multiple concept options per brief (different angles, hooks, tones)
- [ ] Strongest shot list / shot directions selected automatically
- [ ] Hook and pacing recommendations per platform (TikTok, Shorts, Reels, YouTube)
- [ ] Automatic script → storyboard → shot plan → prompt pack
- [ ] Reusable style presets, character sheets and brand kits
- [ ] Cost/time estimate before the job starts
- [ ] My own direction stays in the loop: I can pick, edit, reject or override any idea

---

## Phase 4 — Local quality loop (BUILDING)

**Outcome:** the studio checks its own work before calling a job done.

- [ ] AI evaluator checks framing, character/style consistency, motion, audio, captions and finish
- [ ] Automatic quality flags with revision suggestions
- [ ] Failed checks return to approval with exact revision + error
- [ ] Compare local outputs against reference styles and pick the best take
- [ ] Human final approval remains required for delivery
- [ ] Quality metrics recorded in the dashboard and audit trail

---

## Phase 5 — Uploaded video → Blender animation (NEXT)

**Outcome:** send a video, say **"animate this in Blender"**, and get a matching animated result as close as possible, one-to-one.

- [ ] Accept uploaded video from ChatGPT or Telegram
- [ ] Analyze motion, camera angle, cuts, timing, subjects and style
- [ ] Rebuild as a Blender scene/animation targeting the same motion, framing and pacing
- [ ] Show side-by-side preview and confidence/limitations
- [ ] Support edits: change character/style while keeping motion
- [ ] Local render first; cloud recommended only if it clearly improves the match

---

## Phase 6 — Local + cloud mesh (NEXT)

**Outcome:** local and cloud work together seamlessly — with cloud always approved.

- [ ] Local tries first; if it can't do the style or hits quality/speed limits, recommend cloud or another engine
- [ ] Provider/model/live quote/max_cost shown before approval
- [ ] Automatic hybrid split: local base shots + cloud hero shots in one job
- [ ] Automatic style handoff ("copyright/style on Hicks Field" → local picks up / cloud covers what local can't)
- [ ] Cloud provider routing by cost/capability with full transparency
- [ ] Never spend cloud credits or auto-retry paid calls without explicit approval
- [ ] Local queue keeps working when the PC is off; VPS holds jobs and falls back to Ollama for chat

---

## Phase 7 — Full production house (ROADMAP)

**Outcome:** one studio covers the whole creative pipeline from idea to platform-ready versions.

- [ ] Multi-shot story arcs and longer narratives
- [ ] Voice, music, sound design and mixing
- [ ] Automatic captions/subtitles and safe-zone layouts
- [ ] Thumbnails, titles, hooks and platform-specific aspect ratios
- [ ] Versions for TikTok, Shorts, Reels, YouTube and ads
- [ ] Batch jobs and multi-job queues
- [ ] Team dashboard/API/MCP
- [ ] More local engines, faster drafts and higher-quality finals
- [ ] Learning loop: winning ideas, styles and prompts feed back into the system

---

## What success looks like

| Goal | Measure |
| --- | --- |
| Can make anything prompted | Any brief maps to a style/engine plan automatically; local handles the core; cloud fills gaps only with approval |
| High-quality local first | Local outputs are good enough to ship without cloud for most jobs; cloud only when it clearly wins |
| Zero surprise spend | Every paid call has provider, model, live quote, max cost and explicit approval |
| Fast iteration | Draft → prepared in seconds; local render queue stays healthy; retries recover automatically |
| Human control | Owner can see, stop, retry, approve and override every job from Telegram, ChatGPT or dashboard |
| Sky-high quality bar | AI quality loop flags issues before delivery; final cut matches the intended style |

---

## What I'm developing in general

I'm building the whole system around **my brain + AI agents**:

- **My brain:** creative direction, prompt/shot systems, taste, model evaluation, quality judgment, cost/quality decisions.
- **AI agents (Codex/Claude):** write and test the software under my direction.
- **Local GPU:** renders at 0 credits — the default engine.
- **Cloud:** the accelerator and fallback — only when it clearly wins, only with my approval.
- **The bigger goal:** a studio that turns any idea into finished work, and a skill set that grows every week: from AI video and prompt systems to training/evaluation, workflow design and local AI operations.

## Why me — AI helped, direction and oversight are mine

AI helped build it, but **none of it would've been created or thought of without me**. The idea, the shape of it, the creative choices, the quality bar and the oversight are mine — I direct the agents, test the output, and decide what ships.

Overseeing every step is how I keep **learning coding and the process** — I ask, test, break things, fix the direction and adapt fast. Bring me onto a team and you get someone who can use these capabilities now, learn whatever the role needs, and grow with the company while growing myself.
