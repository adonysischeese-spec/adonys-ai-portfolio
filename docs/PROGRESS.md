# Progress — What's Built and Measured

A running record of what actually works, what was fixed, and what comes next.

---

## Milestones

### 1. Creative results

- Produced anime fight-scene videos and short-form edits with **millions of views on TikTok**, including paid commission requests
- Prompt and shot system for any style: positive-description prompts that avoid content-filter rejections, character/style consistency, cheap low-res tests before full quality
- Reference cuts and creative tools: ComfyUI, WAN, Z-Image, Higgsfield, Blender, local Blox engine

### 2. Local brain — Personal AI Lab

- Built a 24/7 personal AI assistant around a **56B Qwen model** on llama.cpp
- RTX 4090 + i9-13900K + 64 GB RAM; **1M-token native context**; ~10-second answers; web search/tools
- Telegram hub, persona/tool routing, allowlisted users
- Automatic Ollama fallback on the VPS when the PC is off
- Head-to-head comparisons across frontier and local models; prompt/tool permission tuning
- Ordered start-up chain, nightly backups, Tailscale remote access, owner-approval credit gate

### 3. Universal local-first studio — live loop

- Full loop proven: **ChatGPT → one-tap Telegram approval → PC render → ChatGPT artifact retrieval**
- Job: **Astra Control Room Demo** — 3 shots, 9s narration, 451 frames, ~200s total, 5.48 MB signed MP4, captions enabled, quality flags none, 0 credits
- Read-only dashboard showing worker online, queue clean, completed jobs and artifacts
- One-tap approval UI: Approve & render / Cancel / Details / Jobs / Retry — idempotent, allowed users only
- Retry/recovery: `max_attempts`, auto-requeue prepare failures, render failures return to `awaiting_approval` with exact revision + error, stale lease recovery, `/retry`, attempts/error in `/jobs`
- MCP hardening: `approve_job`, `wait_for_job`, `retry_job`; rate limits with `Retry-After`; tenant isolation; MCP key rotation; Bearer `/mcp`; `chatgpt` approve scope
- **285 tests** passing
- Latest live system commit: `f9afe1e`

### 4. Local-first / cloud-approval policy

Policy now live in capabilities and MCP instructions:

- Prefer high-quality local PC GPU renders at **0 credits**
- Recommend cloud only when it clearly improves quality, speed or professional finish — or local cannot do the style
- Show provider, model, live quote and `max_cost` before asking
- Never spend cloud credits or auto-retry paid calls without explicit owner approval

### 5. Current work — style-agnostic studio

**In progress:**

- Wire **Toon Studio** into the one-shot compiler (engine checks pass)
- Connect engine adapters: Blender, ComfyUI, WAN, Z-Image, Higgsfield
- Automatic style/engine routing from the brief
- Better automatic idea options and shot direction
- Local quality evaluator / self-critique loop

**Next:**

- Local + cloud mesh and automatic hybrid split rendering (approval always)
- Uploaded video → Blender animation (one-to-one motion/camera/timing goal)
- Full production: voice, music, sound, captions, thumbnails, platform versions

---

## Measured numbers

| Metric | Result |
| --- | --- |
| Draft → prepared | **3.7s** |
| Voice | **21s** |
| Compile | **9s** |
| Blender frame render | **144s** for **451 frames** |
| Encode / decode / upload | **17s** |
| Approval → complete | **~200s** |
| Output | 9s narration, 3 shots, 15s cut, **5.48 MB** signed MP4 |
| Captions / quality flags | Captions enabled; **no quality/framing flags** |
| Cost | **0 credits** |
| Tests | **285** passing |
| Local Qwen 56B | 1M-token native context, ~10s answers |
| Hardware | RTX 4090 (24 GB), i9-13900K, 64 GB RAM |

---

## Problems fixed along the way

- Approval is idempotent — tapping twice doesn't double-render
- Failed renders return to approval with exact revision + error instead of silently dying
- Stale leases recover automatically
- Prepare failures auto-requeue up to `max_attempts`
- `/jobs` shows attempts and errors
- Local capability truthfully reports engines/styles it can render
- Paid tools sit behind an owner-approval credit gate
- PC stays awake on AC; display sleeps after 10 minutes; VPS queue holds jobs when PC is off
- Chat falls back to a small Ollama model on VPS when PC is off
- MCP tools added for approve, wait and retry; rate limits return `Retry-After`

---

## What I'm learning / proving next

- Multi-engine local rendering without losing the simple owner experience
- Better idea quality: multiple concepts, stronger hooks, sharper shot direction
- Local quality judgment that catches problems before delivery
- Uploaded-video-to-Blender animation matching
- Local + cloud handoff that stays transparent, fast and zero-surprise on cost
- Making the studio feel like "prompt anything, get finished work" every time

---

## Status snapshot

**LIVE:** ChatGPT/Telegram control · automatic shot plans · one-tap approvals · local headless Blender renders · queue/retry/recovery/dashboard · signed artifacts · cost approval policy · local Qwen assistant · 285 tests

**BUILDING:** Toon Studio wiring · ComfyUI/WAN/Z-Image/Higgsfield adapters · style graph · smarter ideas/shot direction · local quality loop

**NEXT:** local + cloud mesh · hybrid split rendering · uploaded video → Blender animation · richer production (voice/music/captions/platform cuts)

**VISION:** one studio, any style, any brief, any platform — local-first, approval-first, built by my brain + AI agents.

## Why me

AI helped build it — but the idea, the shaping and the oversight are mine. I direct every step, learn the code and the process as I go, adapt fast, and want to grow with a company while growing myself.
