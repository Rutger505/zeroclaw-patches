# zeroclaw-patches

Patch queue on top of [zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw) releases. Not a fork: only `.patch` files plus the upstream version they apply to. CI checks out the upstream tag, applies the patches, builds the same `x86_64-unknown-linux-gnu` archive upstream ships (binaries + `web/dist`) and publishes it as a GitHub release.

The `zeroclaw` role in [homelab-infrastructure](https://github.com/Rutger505-Org/homelab-infrastructure) installs from these releases (`zeroclaw_version`, `zeroclaw_sha256`).

## Layout

- `release.env`: `ZEROCLAW_VERSION` (upstream tag without `v`) and `PATCH_RELEASE`. Release tag: `v<ZEROCLAW_VERSION>-p<PATCH_RELEASE>`.
- `patches/series`: patches in apply order.
- `patches/*.patch`: `git format-patch` output against the upstream tag.

## Patches

- `0001-gateway-ws-model-provider.patch`: `/ws/chat?model_provider=<family>.<alias>` sets the model for that conversation only, without touching config. Used by [someclaw](https://github.com/Rutger505/someclaw)'s model picker. Drop it once upstream has an equivalent.
- `0002-daemon-fast-shutdown.patch`: SIGTERM stops the daemon in milliseconds: no unbounded wait for running turns (a tool waiting on the restart hung it until systemd's SIGKILL), no 500 ms grace on the status writer, runtime shutdown with a timeout. Reload unchanged.
- `0003-gateway-ws-ask-user.patch`: `ask_user` works on `/ws/chat` (channel `wss`), free-form and with choices: gateway sends `{type:"ask_user", request_id, question, choices, timeout_secs}`, client answers `{type:"ask_user_response", request_id, answer}`. Timeout/detach = tool error. Used by someclaw's question card.
- `0004-gateway-ws-attach.patch`: a second socket on a session follows its running turn: `{type:"attach"}` → `{type:"attached", running, turn_id, replayed}`, the turn's frames so far (streamed deltas merged), then live up to `done`/`aborted`/`error`. Read-only (`ATTACHED_READ_ONLY`). Used by someclaw to show steps after its own restart mid-turn.
- `0005-tools-sessions-list-name-query.patch`: `sessions_list` shows each session's `name` (thread title) and takes an optional `query`: full-text search via `sessions_fts`, only matching sessions (newest first). Search no longer breaks on a word with a `"`.
- `0006-gateway-ws-subagent-events.patch`: a `spawn_subagent` call on `/ws/chat` streams the subagent's steps live: `{type:"subagent_event", parent_call_id, event}`, `parent_call_id` = the spawn's `tool_call` `id`, `event` = `{type:"subagent_start", run_id}`, the child's `tool_call`/`tool_result` (same shape as the parent's), `{type:"subagent_end", success, error}`. Tool steps only, no subagent text. No stream (cron, other channels): unchanged.
- `0007-cli-sigpipe-exit-quietly.patch`: one-shot CLI commands (`config`, `status`, `update`, `cron`, `models`, ...) restore the default SIGPIPE, so `zeroclaw config list | head` exits quietly instead of panicking in `println!` (`panic = "abort"` → SIGABRT + coredump). Long-running commands (daemon, gateway, agent, ...) keep SIGPIPE ignored. Drop it once upstream handles this.
- `0008-gateway-ws-subagent-usage.patch`: a `spawn_subagent` child's token usage (accepted, rejected and summary attempts) counts in the parent turn on `/ws/chat`: `done` `input_tokens`/`output_tokens`/`tokens_used`/`usage_by_provider`/`cost_usd` include it, new `subagent_input_tokens`/`subagent_output_tokens` give its share (null without one). Context meter (`last_*`) and provider/model identity stay the parent's. No frame for the usage itself. ACP/RPC unchanged.
- `0009-skills-repo-docs.patch`: SKILL.md frontmatter `repo_docs: <path>` (or a list) appends each file after the skill body wherever full instructions reach the model (`read_skill`, full mode, `always` skills): `--- repo docs: <path> ---` + content, or `--- repo docs: <path> (not found) ---`. `~` = home. Read at delivery time, so repo edits (e.g. a repo's `AGENTS.md`) show up live. Compact summaries unchanged.
- `0010-agent-sticky-context.patch`: pinned blocks that stay in context across turns, every channel. `read_skill` pins the skill body + its `repo_docs`; the first tool call touching `<root>/<repo>/…` (`[sticky_context] roots`, default `~/Source`; root itself or globs don't count; shell commands tokenized, `cd` tracked) loads that repo's `files` (default `AGENTS.md`), keyed by realpath so a skill's repo_docs dedupes. First touch by a `block_tools` call (`file_write`, `file_edit`) isn't executed: result = docs + "repeat the call". Block `<pinned-context key sha>…</pinned-context>` rides in the tool result; once that's gone from the request it's appended (request copy only) to the user message of the turn it was loaded in (fallback: first user message), never the system prompt, so the cache holds. Per turn re-read: changed → refresh at the current turn, missing → dropped. Limits `max_blocks` 5 / `max_chars` 80000, least recently touched evicted. Stored in `session_metadata.pinned_context`, cleared with the session's messages / `/new`. Subagents get a fresh unsaved set.
- `0011-gateway-session-truncate.patch`: `POST /api/sessions/{id}/truncate` `{keep, expected_len?}` keeps the first `keep` messages, deletes the rest (one sqlite transaction, FTS via trigger), clears pinned context, advances the session generation so open sockets reload. 409 `turn_running` / `history_changed`, 400 keep out of `1..=len`, 404, 501 for non-sqlite backends. Returns `{session_id, kept, deleted}`. For someclaw's "reset to here".
- `0012-providers-rate-limit-reset.patch`: 429 responses keep their reset headers (`retry-after`, `anthropic-ratelimit-unified-reset`/`-representative-claim`, `anthropic-ratelimit-*-reset`, `x-ratelimit-reset-*`; nothing else read) as `RateLimitInfo` on `ProviderHttpError` / `StreamError::HttpStatus`. Reliable backoff prefers a typed retry-after under its cap. `/ws/chat` error frame + event: `code: "RATE_LIMITED"`, `retry_after_secs`, `reset_at` (RFC3339), `rate_limit_window`, nulls omitted.

## Workflow

Commit straight to main: CI applies the patches, tests and builds, and publishes the release only when green (a failed build releases nothing, so the tag stays free). Then bump `zeroclaw_version` and `zeroclaw_sha256` in homelab-infrastructure.

New upstream version:

1. Set `ZEROCLAW_VERSION`, `PATCH_RELEASE=1`.
2. Patch doesn't apply: clone upstream at the tag, `git am patches/*.patch`, fix, `git format-patch -o patches/ v<version>`.
3. Push to main, check the build.

Changing a patch: edit it the same way, bump `PATCH_RELEASE` (main skips publishing when the tag already exists).

Building on the zeroclaw VM is off limits: a release build runs it out of memory.
