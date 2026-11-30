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
5. Cron result to origin session, turn watchdog, cross-channel session (use the WhatsApp thread in someclaw without forking; replaces `<continued-from>`).
6. Outbox/scheduled/media-marker/handoff (`POST /someclaw/send`): stay in someclaw, TEST ONLY vs 0013 resume + steer inbox (e.g. scheduled msg during resume landing twice). No cleanup script for old `<loaded-skill>`/`<cut-off-turn>` blocks in sessions.db (Rutger: no).

Stays in someclaw: titles, pairing, search, drafts, archive, unread, previews, per-chat model (0001), ask_user routing (0003), attach (0004), holding sockets.

Status
- [x] 0 upgrade (v0.9.0)  - [x] 1 built (0010)  - [x] 1 live (p3) + someclaw cleanup deployed 6dbccc6 (skills.ts/unpin gone, truncate via 0011, dead turns gone, 429 via 0012)  - [x] 2 live p4, WS kill-tested 2x (resume attempt 1+2 OK, someclaw dc19e63 reattaches, no resend); WhatsApp kill-tested 2026-11-30 OK (0013, v0.9.0-p4 released, x86_64 sha256 66bcf888b5deddf2eeedb7699e63babe433745d9752a283bfa07ca7041d60d52) - [x] 3 (someclaw side deployed 2026-11-29; 0012 untested vs real 429)  - [x] 4 checked

Item 2 design (built as 0013)
- Journal: sqlite table `turn_journal` (turn_id, session_key, origin ws|channel + reply target, seq, kind user|assistant_calls|tool_result|steer, json, attempt). Written durably per step (shutdown aborts futures, nothing runs on cancel); deleted in the same tx as the final history write. History unchanged: only final answer.
- Hooks: sink on ToolLoop (turn/mod.rs: before tool exec = calls in flight, after append_tool_round = results, steer appends; WS also agent.rs round_added). Channels pass new_messages_out None: sink gets the slice itself.
- Boot: read journals BEFORE settle-running-turns (#11523) and channel orphan closure. Resume if attempt < 2 and age < 15 min, else today's interrupted marker. One resumer after gateway + channels are up.
- Killed mid-execution tool: never re-run. Synthetic result per open call id: "interrupted by daemon restart, result unknown; check state before retrying" (update-now / systemctl restart kill the daemon themselves).
- Resume runners: WS turn body pulled out of the socket handler, runs headless, visible via attach (0004) + ws_turn_watch. Channels: synthetic PendingTurn into the orchestrator lane (/stop, queueing keep working).
- Steers: per-session inbox owned by ZeroClaw. During turn → drained into loop (exists). While killed → journal → delivered on resume. After final drain (STEERING_CLOSED / NoActiveTurn today) → queued as next turn server-side.
- Channels (WhatsApp): message during a running turn = steer into it (unless interrupt_on_new_message), not a queued next turn.
- Pitfalls: config may change across restart (drop calls to removed tools); pending approval/ask_user re-asked; WS user msg not persisted at turn start (journal row 0); partial streamed text lost.

Progress log (autonomous run from 2026-11-29 'go': steps 1 someclaw cleanup ✓ → 2 patch 0013 → release+bump → test kill/steer WS+channel → remove workarounds someclaw + sync defer → 5 watchdog, cron-to-origin, cross-channel session)

- 2026-11-29 17:05: p4 CI green + released. Next: homelab bump PR → p4, merge, verify live; then kill/steer tests.
- 2026-11-29 17:15: homelab PR #127 (bump p4) green, merging. After kill: check `zeroclaw --version` = p4, then tests (kill mid-turn WS + channel, steer during kill, steer after final drain).
- 2026-11-29 16:40: p4 LIVE (zeroclaw --version v0.9.0-p4), turn_journal filling. Next: kill test = `sudo systemctl restart zeroclaw` from inside a turn; expect resume (attempt 1) + someclaw NOT resending (sees running via attach). Then someclaw/sync cleanup.
- 2026-11-29 18:35: kill test #1: `sudo systemd-run --on-active=20 systemctl restart zeroclaw` from session gw_dab9a060 turn d49549f6 (also applies config.toml schema-4 rewrite warning). After: check journalctl resume lines, turn_journal attempt=1, someclaw did NOT resend (no <cut-off-turn> in next msg).
- 2026-11-29 18:50: kill test 1 OK on ZeroClaw side (resumed, attempt 1, in-flight sleep got synthetic interrupted result) BUT someclaw still resent <cut-off-turn> (landed as steer). someclaw dc19e63 drops resend/inflight steps/steer-forwarding, attaches instead: deploying. Next: kill test 2 (expect no resend), then sync restart-deferral removal.
- 18:41: kill test 2 fired (someclaw dc19e63 live). Check: someclaw log 'attached ... resumed', no 'resending'.
- 2026-11-29 18:55: kill test 2 OK (attached resumed attempt 2, no resend). zeroclaw-config PR #163 drops sync restart deferral: HOLD until WhatsApp kill test. Next: WhatsApp kill test with Rutger, merge #163; item 5 needs design talk (cross-channel session).
- 2026-11-30 05:29: WhatsApp kill test: turn 09fcfb18 (tel tot 5, sleep 30) running; restart via systemd-run +30s. After: check journal resume of 09fcfb18 attempt=1, reply arrives on WhatsApp, then merge zeroclaw-config #163.
- 2026-11-30 05:33: WhatsApp kill test PASSED (turn 09fcfb18 resumed attempt 1, finished, reply on WA, journal cleared). zeroclaw-config #163 (drop restart defer) merged. Finding: channel turns persist full tool rounds in history (upstream, pre-0013; e.g. 'Zet mn pc aan' 2026-11-29) → violates no-tool-results rule; candidate patch. Remaining: item 5 (Rutger to choose).
- 2026-11-30 05:40: correction: channel tool rounds in history = NOT upstream bug/patch: config `[runtime_profiles.unbounded] keep_tool_context_turns = 8` (since 2026-11-02 port); gateway WS ignores it. Fix: zeroclaw-config PR #164 sets 0, waiting for Rutger's merge ok (config.toml → 1 restart). Remaining: item 5 (Rutger to choose).
- 2026-11-30 05:52: #164 merged (Rutger). Rutger: no cleanup script; edge cases test-only (item 6). Now: research + design item 5 (watchdog, cron-to-origin, cross-channel session), agree with Rutger before building.

Item 5 research (2026-11-30, /tmp/zc-research = v0.9.0 + p4)
- Watchdog: provider stream stall already bounded (STREAM_IDLE 300s, providers lib.rs:1239); channel turns wall clock message_timeout_secs×scale = 4h (orchestrator :10606); WS turns NO wall clock (ws.rs:3057/3128); tools not raced vs cancel token (tool_execution.rs:476-487) → abort hangs on stuck tool. Design 0014: select! tool future vs token (kill_on_drop children) + WS wall clock = channel budget, error code turn_timeout via existing aborted path. Hard wall clock, no idle timer (buildq/gh run watch silent 30+ min). Verify: channel timeout branch (:11525) keeps journal steers.
- Cron→origin: cron 'main' isn't a real session (no history load/save, scheduler.rs:850, loop_.rs:2210); no gateway delivery target; delivery defaults skip whatsapp + gateway (delivery_defaults.rs:3). Upstream PR #11441 (open, approved; needs #11438/#11440 post-0.9.0): conversation_binding column, channels only. Design: build on #11441 schema, add gateway sessions via registered hook: wait until session idle → append [cron] exchange via SessionBackend + event so someclaw refreshes; config jobs need explicit origin_session; add whatsapp to AUTO_DELIVERY_DEFAULT_CHANNELS.
- Cross-channel: same sessions.db but ws.rs:628 forces gw_ prefix; gateway rewrites whole transcript, channels append + in-memory cache (mod.rs:242) → two writers clobber. Design: /ws/chat on a rocky channel key → inject as synthetic channel message flagged deliver-to-web (one writer/lock/steer inbox), channel turns record ws_turn_watch frames (attach + live view), /running lists channel keys; someclaw drops readOnly/fork, keeps parseFork for old forks. Risk: big rebase surface in orchestrator/mod.rs.
- 2026-11-30 06:00: Rutger: build all 3 (item 5). Order: 0014 watchdog → 0015 cron-to-origin (on #11441 schema) → 0016 cross-channel → someclaw side. Commits stack in /tmp/zc-research (on p4), subagent per patch, cargo check via buildq -j3; then format-patch, bump p5, CI, homelab bump, then someclaw.
- 2026-11-30 07:xx: 0014 committed /tmp/zc-research 00b3b28 (tests turn_watchdog_*, 4 crates; WS error code lowercase `turn_timeout`; process_group.rs in tools). rustc OOM at -j3/-j2 on runtime tests → use CARGO_INCREMENTAL=0 -j1. 2 gateway ws tests fail already on 0013 (not in CI filter). Next: 0015 cron.
- 0015 committed c183692 (tests cron_origin_*, runtime + gateway). Event on /ws/chat sockets of that session: {"type":"session_appended","session_id","source":"cron","job_id","messages","timestamp"}; config `[cron.<id>].origin_session`; exchange `[cron:<id> <name>] ...`. Next: 0016 cross-channel.
- 0016 committed e355b45 (tests cross_channel_*, channels/gateway/tools). WS protocol for channel keys in commit body. Next: export 0014-0016, p5, CI.
- 2026-11-30 13:05: p5 released (CI green, sha 55a47479…). homelab PR #128 bump p5. someclaw: 09502e5 (0014) + 6435e0b (0015) committed not pushed (deploy after p5 live); 0016 broker WIP uncommitted (channelClosed/onChannelEvent missing). Next: merge #128 → verify p5 live → bin/deploy someclaw → finish 0016 someclaw side (subagent) → drop fork code.
- 2026-11-30 13:10: p5 LIVE (#128 merged). someclaw 6435e0b deployed (0014+0015 UI). 0016 broker WIP in someclaw git stash '0016 broker WIP'. Next: subagent finishes 0016 someclaw side, deploy, e2e on WhatsApp thread with Rutger.
- 2026-11-30 13:15: someclaw affe1ba deployed (0016 side: writable WA thread, forks removed, old forks still render). someclaw skill updated. ITEM 5 BUILT. Open: live tests with Rutger (send in WA thread → reply only in someclaw; steer during WA turn; ZeroClaw restart mid channel turn; unread), 0012 vs real 429, item 6 edge-case tests.
- 2026-11-30 16:00: cron-to-origin live test OK (gw thread, mid-turn queued until turn end + idle, no other threads/WA). 0015 info logs ("queued"/waiting) not in journalctl (log level?).
