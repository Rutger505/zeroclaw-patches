# Plan: agent logic out of someclaw, into ZeroClaw

Goal: someclaw = view only. Done when someclaw doesn't write the gateway SQLite, doesn't assemble prompts/context, and zeroclaw-config/sync no longer defers restarts. Logic works for every channel (WhatsApp too).

Rules
- Per item: search upstream → design, agree with Rutger → patch here (or upstream PR) → bump PR homelab-infrastructure → only then remove the someclaw workaround (main, bin/deploy). Never remove a workaround before its replacement is live.
- Upstream PR > own patch (every patch costs a rebase per release).
- No full tool results in session history; context volatile except explicitly pinned blocks.

Findings (2026-11-28, upstream v0.9.0 is latest, we run 0.8.7)
- WS persist (`persist_agent_conversation_state`, `durable_chat_messages`) keeps user/assistant text only, but the WHOLE user message, so someclaw's prefixes persist: 17 `<cut-off-turn>` msgs (~329k chars), 159 `<loaded-skill>` msgs (~1.4M chars) in sessions.db. Item 4 = yes, costs tokens now.
- Sticky context: nothing upstream for auto project docs / sticky read_skill. Related: RFC #9998 accepted, PR #10407 (session prompt attachments, model-managed via tools, +28k lines, open), #11698 (project context once per session).
- Steering: exists in gateway Agent loop (`SteeringInput`, `drain_steering_messages`, `session/steer` RPC #11132, WS same-socket `steering_tx`). Attached sockets (0004) are read-only. Channels: `steering: None` (#10893 open). Resume after restart: nothing upstream except ACP/Code checkpoint #10197.
- Dead turns at startup: fixed upstream #11523, in v0.9.0.
- Truncate: no route; backend has `rewrite_messages`/`remove_last`; draft #11381.
- 429: headers dropped in `api_error` (providers lib.rs); Retry-After #11768 / draft #12542; ratelimit-reset headers: nothing.
- Cron back to origin: #11441 open. Watchdog: `stall_timeout_secs` default 0 (#10168).
- One session across channels (WhatsApp thread in someclaw, no fork): nothing upstream.

Items
0. Upgrade to v0.9.0 (gets #11523 = item 3a, steering work).
1. Sticky context (pinned blocks: read_skill + repo_docs, AGENTS.md of touched ~/Source/<repo>). Then remove someclaw server/skills.ts.
2. Resume killed turns + steers, ZeroClaw sole owner. Then remove someclaw cut-off-turn resend, inflight journal, steer carry-over; sync restart deferral.
3. Small: dead turns at startup (via 0.9.0), truncate API, 429 reset headers to clients.
5. Later: cron result to origin session, turn watchdog, cross-channel session (use the WhatsApp thread in someclaw without forking; replaces `<continued-from>`), outbox/scheduled/media-marker/handoff edge cases.

Stays in someclaw: titles, pairing, search, drafts, archive, unread, previews, per-chat model (0001), ask_user routing (0003), attach (0004), holding sockets.

Status
- [x] 0 upgrade (v0.9.0)  - [x] 1 built (0010, p2)  - [ ] 1 live  - [ ] 2 - [ ] 3 (3a via 0.9.0; 0011 truncate, 0012 429 headers in p3)  - [x] 4 checked
