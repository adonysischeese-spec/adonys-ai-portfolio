# Architecture — How the Studio Works

The studio is a remote-controlled, local-first production system. It is designed so a non-technical owner can stay in control of scope, spend and the final cut — while heavy work happens in the background on a local RTX 4090.

---

## High-level flow

```mermaid
flowchart LR
    idea[Idea / brief] --> chat[ChatGPT tools / Telegram]
    chat --> vps[VPS control room<br/>queue · approvals · artifacts · dashboard]
    vps --> approval{Owner approval<br/>one tap · cost shown}
    approval -->|local| worker[PC worker<br/>outbound over Tailscale]
    worker --> gpu[RTX 4090<br/>headless Blender / local engines]
    gpu --> post[Render · captions · encode · upload]
    post --> vps
    vps --> out[Finished MP4<br/>Telegram + ChatGPT]
    approval -->|cloud only if it clearly wins| quote[Provider · model · live quote · max cost]
    quote --> approval
```

---

## Components

### 1. ChatGPT / MCP layer

Custom tools connect ChatGPT to the studio so an idea can become a job without leaving the chat:

- List capabilities, styles and engines
- Create and estimate drafts
- Submit jobs for approval
- Track status and wait for completion
- Retry failed jobs
- Retrieve finished artifacts via signed links

**Hardening:** rate limits with `Retry-After`, tenant isolation, MCP key rotation, Bearer `/mcp`, separate `chatgpt` approval scope. OAuth provider is not enabled; path key + Bearer secure the live connection.

### 2. Telegram hub

Mobile control for the owner:

- `/video`, `/jobs`, `/approve`, `/retry` commands
- Inline one-tap **Approve & render**, Cancel, Details, Jobs, Retry
- Approval cards show title, length, shots, engine and cost — local renders show **0 credits**
- Alerts, status messages, artifact delivery
- Owner-only allowlist (3 allowed user IDs; owner chat `5471348440`)
- Bot hub service runs on the VPS (`hermes-telegram-hub.service`), bots `hermes` + `forex` enabled

### 3. VPS control room

A 24/7 Ubuntu VPS runs the control room:

- Job queue and states
- Approval cards and decisions
- Retry/recovery logic
- Dashboard and job history
- Audit trail
- Signed artifact download links
- Holds work when the PC is off
- Chat falls back to a small Ollama model if the PC is offline

### 4. PC worker + local GPU

- Outbound worker on the home PC connects to the VPS over Tailscale (no inbound port forwarding)
- Picks up local jobs, prepares shot plans and prompt packs, runs local engines
- **Blender runs headless in the background** — no window opens on the desktop
- RTX 4090 (24 GB) renders frames; i9-13900K + 64 GB RAM
- PC stays awake on AC; display sleeps after 10 minutes
- Local renders cost **0 credits**

### 5. Local brain

- Qwen 35B/56B served locally on llama.cpp (IQ4_XS), endpoint on the PC
- 1M-token native context, ~10-second answers, web search and tools
- Persona/tool routing; allowlisted users
- Automatic Ollama fallback on the VPS when the PC is off
- Ordered start-up chain; nightly backups; Tailscale remote access

### 6. Cost guard — local-first policy

The policy is live in capabilities and MCP instructions:

- Prefer high-quality local PC GPU renders at **0 credits**
- Recommend cloud only when it clearly improves quality, speed or professional finish — or local cannot do the style
- Show provider, model, live quote and `max_cost` before asking
- Never spend cloud credits or auto-retry paid calls without explicit owner approval
- Paid tools sit behind an owner-approval credit gate

---

## Job lifecycle

1. **Draft** — created from ChatGPT, Telegram or dashboard.
2. **Prepared** — idea becomes script, shot plan, style and prompt pack (`3.7s` measured).
3. **Awaiting approval** — owner gets one-tap card with title, length, shots, engine, cost.
4. **Queued** — approved job enters the local queue.
5. **Rendering** — PC worker renders frames headless on the RTX 4090.
6. **Finishing** — captions, encode, upload; signed artifact link created.
7. **Complete** — MP4 returned to Telegram and ChatGPT; quality flags recorded.
8. **Failed** — returns to `awaiting_approval` with exact revision + error; max attempts, auto-requeue of prepare failures, stale lease recovery; `/retry` available.

---

## Payment and approval behavior

- Local job: approval card shows **Cost: 0 credits**
- Cloud job: provider, model, live quote and `max_cost` shown before approval
- No cloud credits spent without explicit approval
- No auto-retry of paid calls without approval
- Monthly spend cap supported in policy (`max_cost`)
- Owner-approval credit gate protects paid tools

---

## Testing and verification

- **285 tests** covering queue, approvals, retries, dashboard and live loop behavior
- Proven demo run: 3 shots, 9s narration, 451 frames, ~200s, 5.48 MB MP4, captions enabled, quality flags none, 0 credits
- Signed artifact download verified end to end
- Git commits track milestones (latest live system commit: `f9afe1e`)

---

## Current proof vs the bigger architecture

The live renderer proof is Blox block/toon + headless Blender. The architecture is **engine-agnostic**:

- Toon Studio engine checks pass; next step is wiring it into the one-shot compiler
- Adapters planned/next for ComfyUI, WAN, Z-Image, Higgsfield
- Cloud models are tracked with provider/model/live quote/max cost; approval-gated
- Uploaded-video-to-Blender animation and automatic hybrid local/cloud split are roadmap
- The queue, approvals, artifacts, dashboard and cost policy stay the same as engines expand

---

## Security and operations

- Owner-only Telegram allowlist
- MCP Bearer key + key rotation; tenant isolation
- Signed artifact links with expiry
- Nightly backups on VPS
- Tailscale private network
- PC stays awake; VPS queue holds jobs if PC is off
- Audit trail and dashboard visibility for every job
