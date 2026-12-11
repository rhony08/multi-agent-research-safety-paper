# `agent-bus` Architecture, Security & Code Review Feedback

**Reviewed:** 2026-12-10  
**Target Use Case:** Cross-agent MCP coordination & remote execution/steering hub connecting **Gemini Web**, **Antigravity (`agy`)**, **Claude Code**, **OpenCode**, **OpenClaw**, **DeepSeek Harness (`dsh`)**, and **Hermes Agent**—including letting Gemini Web trigger, steer, follow up, and check status on local agents without opening a terminal.

---

## Executive Summary

**What's already strong:**
- Zero-dependency pure Go stdlib design (~6–9 MB binary) with a clean `serve` / `stdio` bridge / `worker` / `presence` / `call` architecture.
- Standards-compliant built-in OAuth 2.1 AS (`internal/oauth`) with RFC 9728 / 8414 / 7591 DCR, PKCE, and RFC 9207 `iss` parameter tailored for Gemini Web Connected Apps.
- Solid process-group lifecycle management in `internal/worker/worker.go` (`Setpgid`, lease renewals, capped output + `$AGENT_BUS_RESULT_FILE`, task epochs, graceful lease release).

**What needs fixing / evolving (prioritized for implementation):**
- **P0 (Security & Correctness Bugs):** 6 concrete bugs including shell command injection in `worker.go`, a concurrent data race + lost-write bug in `Store.Flush()`, `presence` stealing unread inbox messages, in-memory-only OAuth state (unlinking Gemini Web on restart), ignored `-cors` flag, and hanging stdio bridge on hub errors.
- **P1 (Gemini Web & LLM Usability):** Trim the 48 advertised MCP tools via `-profile core` (~8 tools by default), gate destructive admin tools (`bus_reset`/`bus_purge`), and add blocking `bus_task_wait` using `store.Subscribe()` so Gemini Web doesn't require manual polling turns.
- **P2 (True Cross-Agent Steering & Headless Adapters):** Upgrade `worker` from one-shot batch execution to **stateful session-resuming/steerable workers** (`external_session_id` + `-resume`/`-steer`) with concrete adapters for `agy`, `claude`, `opencode`, `dsh`, and `hermes`.

---

## P0 — Security & Correctness Bugs (Fix First)

### 1. Shell Command Injection in `worker.go`
- **Where:** `internal/worker/worker.go` (`render`, `execute`, lines 499–539); documented in `README.md` (line 407) and `cmd/agent-bus/main.go` (line 161–163).
- **Bug:** `w.render(t)` expands `{{.Title}}`, `{{.Description}}`, etc. directly into a `/bin/sh -c` string without shell escaping. Any task title/description containing `$(...)`, backticks, or quotes executes arbitrary shell commands on the worker host. Because Gemini Web (exposed to untrusted web content) can create tasks via MCP, this is a direct prompt-injection-to-RCE vector.
- **Fix:**
  - Remove or opt-in-gate raw `text/template` expansion into `/bin/sh -c`, or provide a shell-escaped template helper (`{{shell .Description}}`) and disallow raw unescaped fields by default.
  - Prefer passing task data strictly via environment variables (`"$AGENT_BUS_TASK_DESCRIPTION"`) or an explicit `argv` mode without `/bin/sh -c`.
  - Update `README.md` and `examples/` to never show `{{.Title}}` / `{{.Description}}` inside `/bin/sh -c`.

### 2. Concurrent Data Race & Lost Writes in `Store.Flush()`
- **Where:** `internal/store/store.go` (`Flush`, lines 1134–1179).
- **Bug:**
  1. `Flush()` copies **pointers** (`*model.Agent`, `*model.Message`, `*model.Task`, `*model.Session`, `*model.Dispatch`, `*model.Project`) into `snap`, releases `s.mu.RUnlock()`, and then runs `json.MarshalIndent(snap, "", "  ")` with no lock held. Concurrent requests mutate those structs/maps (`m.ReadBy`, `t.Notes`, `a.LastSeen`, `sess.Status`), causing Go data races and potential `fatal error: concurrent map iteration and map write` panics.
  2. `s.dirty = false` is set unconditionally after writing the file; any mutation that occurs *while* `json.MarshalIndent` / `os.WriteFile` is running gets `dirty` cleared and is silently lost until another write occurs.
- **Fix:**
  - Either marshal JSON **inside** `s.mu.RLock()` (state is small enough that in-memory JSON encoding is sub-millisecond) OR deep-copy structs/maps before releasing `RLock`.
  - Use a monotonic `dirtySeq uint64` counter: capture `seq := s.dirtySeq` under `RLock`, and after `os.Rename`, only clear dirty if `s.dirtySeq == seq` under `Lock`.
  - Add a `-race` test hammering mutations concurrently with `Flush()`.

### 3. `agent-bus presence` Steals Unread Inbox Messages from the Real Agent
- **Where:** `cmd/agent-bus/main.go` (`cmdPresence`, line 489).
- **Bug:** `presence` polls `bus_inbox` with `"unread_only": true, "mark_read": true` in a background process (`&`) and prints messages to backgrounded stdout. When the actual LLM agent (`opencode`, `claude`, `agy`) later calls `bus_inbox { unread_only: true }`, its messages are already marked read and silently disappear.
- **Fix:** Change `presence` to use `"mark_read": false` and track seen message IDs locally in memory so it only prints each new message once without consuming the agent's mailbox.

### 4. OAuth State Is Purely In-Memory (Unlinks Gemini Web on Restart)
- **Where:** `internal/oauth/oauth.go` (lines 68–73, 131–149) and `cmd/agent-bus/main.go` (lines 277–291).
- **Bug:**
  - Dynamically registered OAuth clients (`POST /register`), access tokens, and 30-day refresh tokens live only in memory. Every hub restart wipes Gemini Web's registration and tokens, breaking the Connected App until manually re-linked.
  - `oauth.Server.janitor()` has no `ctx` cancellation (leaks goroutine in tests/restarts) and never evicts expired `s.refresh` entries.
- **Fix:**
  - Persist OAuth `clients` and `refresh` tokens (with `0600` file permissions, atomic temp-file rename) next to `-state` (e.g., `-oauth-state` or `<state-dir>/oauth.json`).
  - Pass `context.Context` into `janitor(ctx)` and prune expired `s.refresh` tokens as well.

### 5. `-cors` Flag Is Silently Ignored & `http.go` Auth/Session Hygiene
- **Where:** `internal/transport/http.go` (lines 25–47, 108, 206–222, 378–385).
- **Bugs:**
  1. `HTTPOptions.Origins` (from `-cors`) is never stored on `handler`; `originOK()` hardcodes `localhost` / `127.0.0.1` / `::1` and returns `403` for all other `Origin` headers (also doesn't emit CORS `Access-Control-Allow-*` headers or handle `OPTIONS` preflight).
  2. Line 108 uses `bearer == h.token` instead of `subtle.ConstantTimeCompare`.
  3. `newSessionID()` uses a predictable `time.Now().UnixNano()` loop instead of `crypto/rand`, and `h.sessions` map is never pruned (unbounded growth when clients omit `DELETE /mcp`).
- **Fix:** Wire `o.Origins` into `handler` + `originOK` (and CORS headers/preflight when configured), switch token comparison to `subtle.ConstantTimeCompare`, generate session IDs with `crypto/rand`, and evict stale entries from `h.sessions`.

### 6. `stdio` Bridge Silently Swallows Errors (Hangs MCP Clients)
- **Where:** `internal/transport/bridge.go` (lines 49–65).
- **Bug:** When `client.Do(req)` or `io.ReadAll` fails (or hub returns non-2xx error body that isn't JSON-RPC), `RunBridge` logs to stderr and `continue`s without writing a JSON-RPC error response matching the request's `id` to stdout. MCP clients (Claude Code, opencode, Gemini CLI) hang until their tool timeout expires.
- **Fix:** Parse the incoming request's `id` (if not a notification) and write a valid JSON-RPC `-32000` error response to `out` on transport/HTTP errors.

### 7. Additional Smaller Bugs & Deployment Fixes
- **Federation offline-agent ghosting** (`internal/store/remote.go` line 17; `internal/federation/manager.go` line 70):
  - `UpsertRemote` overwrites `a.LastSeen = time.Now().UTC()` regardless of whether the remote agent is actually `Alive` on the peer, keeping offline remote agents permanently alive. Respect the peer's `a.Alive` / `a.LastSeen` (or filter to alive agents, or track `SyncedAt` separately from `LastSeen`).
  - `Manager.Self` is hardcoded to `"agent-bus"` in `cmd/agent-bus/main.go` line 266; also key `s.remote` by `hub + "/" + name` (or handle collisions explicitly) so two peers with `coder-1` don't overwrite each other.
- **`deploy/agent-bus-worker.service` bugs** (lines 15–20):
  - `MemoryMax=256M` will OOM-kill any Node/Python/Go coding agent (`opencode`, `claude`, `agy`) launched by the worker. Raise or remove `MemoryMax` on the worker unit (keep `256M` only on the hub unit).
  - Line 16 calls `/usr/local/projects/services/agent-bus/bin/agent-bus` instead of `/usr/local/bin/agent-bus`.
  - Line 15 expands `$AGENT_BUS_TASK_TITLE` at systemd/sh launch time instead of per-task.
- **Secrets on process argv** (`deploy/agent-bus.service` line 12): Passing `-token` and `-oauth-admin-password` as CLI flags exposes secrets in `ps aux`. Support reading `AGENT_BUS_TOKEN`, `AGENT_BUS_OAUTH_ADMIN_PASSWORD`, and `AGENT_BUS_OAUTH_CLIENT_SECRET` directly from environment variables in Go as defaults when flags are empty.
- **`deploy/install.sh` mismatch** (lines 59 vs 72): Installs nginx config to `/etc/nginx/sites-available/agent-bus` but tells the user to edit `/etc/nginx/conf.d/agent-bus.conf`.
- **Outdated `kind` enum** (`internal/mcp/tools.go` line 43): `bus_register` only lists `opencode | claude | gemini | openclaw | other`—missing `antigravity`, `deepseek-harness`, `hermes`, and `worker` (note `worker.go` line 223 already registers `kind: "worker"`).

---

## P1 — High-Leverage UX & Safety Upgrades (Especially for Gemini Web)

### 1. Tool Profiles (`-profile core|full`) to Cut 48 Tools Down to ~8
- **Problem:** `tools/list` currently advertises **48 `bus_*` tools**. Every turn in Gemini Web, Claude Code, and opencode pays heavy context overhead and suffers tool-selection confusion (`bus_send` vs `bus_request` vs `bus_ask` vs `bus_task_create`).
- **Fix:** Add `-profile` flag (and optionally separate `/mcp` vs `/mcp/admin` endpoints):
  - **`core` (recommended default for LLM clients, ~8–10 tools):**
    - `bus_agents` (who's online & their capabilities/tags)
    - `bus_overview` (quick status snapshot)
    - `bus_task_create` (dispatch work to a target agent/tag)
    - `bus_task_get` / `bus_task_list` (inspect status & results)
    - `bus_task_wait` *(new — see below)*
    - `bus_task_followup` or `bus_steer` *(new — see P2)*
    - `bus_task_cancel` (stop a running task)
    - `bus_send` / `bus_inbox` (lightweight direct messaging / Q&A)
  - **`full`:** All 48 tools including org/supervisors/projects/dispatch negotiations.
  - **Admin-only guard:** Never expose `bus_reset` or `bus_purge` unless an explicit `-allow-destructive-tools` flag or separate `-admin-token` is used.

### 2. Add `bus_task_wait` (Eliminates Manual Polling in Gemini Web)
- **Problem:** Gemini Web cannot receive server-pushed MCP notifications (`GET /mcp` returns `405`). Currently, dispatching a task from Gemini returns `status: proposed` immediately and forces the user to repeatedly ask *"check status now"*.
- **Fix:** Add `bus_task_wait { id, timeout_seconds (default 45, max 120), return_on_note (bool) }` backed by `store.Subscribe()` (already implemented in `internal/store/store.go:131`).
  - Returns immediately if the task is already `done`/`failed`/`cancelled`/`blocked`.
  - Otherwise blocks until a terminal/blocked state transition or new agent note arrives (e.g., an agent asking for confirmation!), or returns current partial status + latest notes on timeout.
  - This turns Gemini Web → local agent execution into a **single-turn experience** for fast tasks and clean mid-task Q&A.

### 3. Basic Identity Binding / Scoped Tokens (Prevent Impersonation)
- **Problem:** Any MCP caller can set `"from": "lead"` or cancel any agent's task.
- **Fix:** Add optional per-token or per-OAuth-client identity binding (e.g., `-tokens "gemini:SECRET1:lead,coder-1:SECRET2:worker"` or an `X-Agent-Name` header validated against the token's allowed identity). If bound, override/enforce `from`/`by`/`worker` server-side so workers can't spoof `lead` or call admin tools.

---

## P2 — Stateful Cross-Agent Steering & Headless Worker Adapters

### The Core Gap
`internal/worker/worker.go` currently runs **stateless one-shot shell commands** per task and only polls `bus_control_check` for stop/cancel. It **never** preserves the underlying agent's native session/conversation ID or routes follow-up/steering messages back into that same session.

### Proposed Design: Stateful Steerable Workers
1. **Model & Store additions (`internal/model/model.go`, `internal/store/`):**
   - Add `ExternalSessionID string` (and optional `ThreadID string`) to `model.Task` (updated via `bus_task_update` or a `AGENT_BUS_SESSION_OUT_FILE` emitted by the worker command).
   - Add a `bus_task_followup` (or `bus_steer`) tool: appends a follow-up prompt/steering instruction to an existing task (re-queuing it as `assigned` to the **same worker** with `AGENT_BUS_SESSION_ID` + `AGENT_BUS_FOLLOWUP_PROMPT` set, OR delivering it to an active running worker if it supports live steering!).
2. **Worker daemon additions (`internal/worker/worker.go`):**
   - Add `-resume` command flag (invoked when a claimed task has a non-empty `ExternalSessionID`, with `AGENT_BUS_SESSION_ID` and `AGENT_BUS_FOLLOWUP_PROMPT` env vars).
   - Provide `AGENT_BUS_SESSION_FILE` temp file so the `-run` script can write back the native session/conversation ID (`session_id`, `task_id`, `conversationId`, `subagent_id`) after execution.
   - Add optional `-steer` command flag + inbox/followup watcher in `controlLoop` so workers wrapping live-steerable harnesses (**Hermes**, **DeepSeek Harness**, **Antigravity SDK**, **OpenCode HTTP server**) can inject mid-flight messages without waiting for the task to exit.
   - Add optional progress streaming: allow worker scripts to append notes via `agent-bus call -tool bus_task_update` (or a structured progress file) so `bus_task_wait` can wake Gemini Web when an agent needs user confirmation!

### Concrete Headless Worker Adapters to Ship in `examples/worker/`
Because each agent harness has different strengths (and headless/steering primitives), ship ready-made wrapper scripts for each:

| Agent Harness | Initial Exec (`-run`) | Capture Handle (`AGENT_BUS_SESSION_FILE`) | Follow-Up / Steer (`-resume` / `-steer`) |
|---|---|---|---|
| **Claude Code** | `claude -p "$AGENT_BUS_TASK_DESCRIPTION" --output-format json` | Parse `.session_id` from JSON output | `claude -p "$AGENT_BUS_FOLLOWUP_PROMPT" --resume "$AGENT_BUS_SESSION_ID"` |
| **OpenCode** | `opencode run --format json "$AGENT_BUS_TASK_DESCRIPTION"` *(or POST to local `opencode serve`)* | Capture OpenCode `session_id` | `opencode run --session "$AGENT_BUS_SESSION_ID" "$AGENT_BUS_FOLLOWUP_PROMPT"` *(or HTTP API steer)* |
| **Antigravity (`agy`)** | Use **Antigravity Python SDK** (`antigravity-sdk-python`) or local Antigravity conversations HTTP API / headless CLI — no manual terminal needed | Save `conversationId` | Send follow-up prompt directly to the same `conversationId` via SDK/HTTP API |
| **Hermes Agent** | `hermes` CLI / gateway task | Capture `session_id` / `subagent_id` | `hermes --resume "$AGENT_BUS_SESSION_ID"` or live `delegate_task(action="steer")` |
| **DeepSeek Harness (`dsh`)** | `dsh` worker / `dsh_spawn` | Capture agent/session handle | `dsh_followup` / `send_message` (steers running agent or wakes idle one) |
| **OpenClaw** | Existing CLI/gateway invocation | Session key | Follow-up via gateway API or `agent-bus call` skill |

---

## P3 — Finalized Target Architecture (Multi-RC VPS Collaboration)

Agreed target design for running **general multi-agent collaboration** (research, coding, game dev, asset generation) on a VPS while balancing weekly provider quotas and keeping per-session contexts short:

### 1. Control Plane vs. Execution Plane
- **Primary Remote Control (RC):** **Gemini Web / Mobile App** (zero terminal needed; planning, checking status/final results, steering, answering approval prompts).
- **Secondary RCs:** **`opencode serve`** and **DeepSeek Harness (`dsh`)** (can also inspect progress, steer, and handle interactive permissions).
- **Local Loop Drivers & Specialist Workers (VPS):** Long-lived `agent-bus worker` daemons executing multi-step loops locally so cloud RCs never time out waiting on multi-minute tasks. RCs read state transitions + final results (plus worker-reported output paths), not noisy intermediate logs.

### 2. Default Agent Role Matrix (Overridable by User in RC)

| Agent / Harness | Default Role | Default Tags | Isolation / Workspace |
|---|---|---|---|
| **Gemini Web / Mobile** | Primary RC, high-level planning, status checks, final review | `rc` | No direct FS; reads summaries + jailed artifacts |
| **`opencode serve` / `dsh`** | Secondary RCs + fast/cheap parallel workers | `rc`, `research-fast`, `code-fast` | Per-worker folder / git worktree |
| **Antigravity (`agy`)** | Local loop orchestrator, planning, browser/UI verification, visual assets | `orchestrator`, `browser`, `assets`, `code` | Dedicated project/research dir |
| **Claude Code** | Deep codebase audit, complex refactors, hard debugging | `code-deep`, `research-code` | Isolated git worktree per task |
| **Hermes / OpenClaw** | Background monitors, scheduled checks, Telegram/chat notifications | `notify`, `monitor` | Read-only / notification scope |

### 3. Required Primitives for Safe Parallel Collaboration
1. **Strict Worker Privilege & Folder Isolation (Security):**
   - Separate worker pools by tag & scoped token (`research-*` vs `code-*` vs `assets` vs `notify`) so untrusted web research can never dispatch commands to unrestricted coding workers.
   - Each worker owns and decides its own working folder/output path and reports `{ workdir, output_path, branch, summary }` back in the task result for the RC.
2. **Git Worktree Isolation for Parallel Coding Workers:**
   - When multiple coding workers (`agy`, `opencode`, `claude`) share a repository in parallel (e.g., game dev features), support an optional `-worktree` flag (or wrapper convention) that checks out `task/<id>` into an isolated `git worktree`, commits changes, and reports the branch + diff summary back to the RC/lead for merge.
3. **Permission / Autonomy Protocol (`autonomy` + `pending_approval`):**
   - Add `Autonomy string` (`"auto"` | `"ask"`, default `"ask"` for mutating/risky tasks) and `PendingApproval *ApprovalRequest` (`{ question, options, default_option, requested_by }`) to `model.Task`.
   - When `autonomy == "auto"`, workers decide safe local actions independently; when a worker needs human sign-off, it sets `status: "blocked"` + `pending_approval`, allowing **any RC** (`Gemini`, `opencode serve`, `dsh`) to approve/reject/steer via `bus_task_followup`.
4. **Jailed Artifact / Asset Handoff (`bus_artifact_get` + Asset Workflow):**
   - Add a read-only `bus_artifact_get` MCP tool jailed strictly to configured artifact/research directories so cloud RCs (Gemini Web) can inspect full `00-FINAL.md` reports or task deliverables without direct VPS filesystem access.
   - For binary/visual assets (e.g., game sprites): either have Gemini RC dispatch visual specs to an `agy` asset worker that writes directly into the repo's `assets/` folder and returns the path, or add a size-capped `/api/artifacts` endpoint jailed per workspace.

---

## Suggested Implementation Checklist (for the Fixing Agent)

- [ ] **P0.1:** Eliminate shell command injection in `internal/worker/worker.go` (remove unescaped template interpolation into `/bin/sh -c`; add unit test with metacharacters like `$(touch /tmp/pwn)`).
- [ ] **P0.2:** Fix `Store.Flush()` data race and lost-write `dirtySeq` bug in `internal/store/store.go`; add concurrent `-race` test.
- [ ] **P0.3:** Fix `cmdPresence` (`mark_read: false` + local seen-ID tracking) in `cmd/agent-bus/main.go`.
- [ ] **P0.4:** Persist OAuth clients & refresh tokens in `internal/oauth/` + pass `ctx` to `janitor()` and prune expired refresh tokens.
- [ ] **P0.5:** Wire `HTTPOptions.Origins` into `originOK` + CORS headers, use `subtle.ConstantTimeCompare` for static bearer token, use `crypto/rand` + TTL pruning for `h.sessions` in `internal/transport/http.go`.
- [ ] **P0.6:** Return JSON-RPC error responses on hub failures in `internal/transport/bridge.go`.
- [ ] **P0.7:** Fix federation remote liveness (`internal/store/remote.go`), `deploy/agent-bus-worker.service` (`MemoryMax`, binary path, env escaping), env-var fallback for secrets in `cmd/agent-bus/main.go`, `deploy/install.sh` path typo, and `bus_register` `kind` enum.
- [ ] **P1.1:** Add `-profile core|full` tool filtering and gate `bus_reset`/`bus_purge` behind `-allow-destructive-tools` or admin token.
- [ ] **P1.2:** Implement `bus_task_wait` using `store.Subscribe()` with timeout and optional wake-on-note.
- [ ] **P1.3:** Add optional token-to-agent identity binding & tag/pool scoping to prevent spoofing and isolate research workers from coding workers.
- [ ] **P2.1:** Add `ExternalSessionID` to `model.Task`, `bus_task_followup` / `bus_steer`, and `-resume` / `AGENT_BUS_SESSION_FILE` support in `internal/worker/worker.go`.
- [ ] **P2.2:** Add headless worker wrapper examples in `examples/worker/` for `claude-code.sh`, `opencode.sh` (updated with session capture/resume), `agy-worker.py` (Antigravity SDK / conversations API), `hermes.sh`, and `dsh.sh`.
- [ ] **P3.1:** Add `Autonomy` (`auto|ask`) and `PendingApproval` fields to `model.Task` so any RC (`Gemini`, `opencode serve`, `dsh`) can resolve permission prompts.
- [ ] **P3.2:** Add `-worktree` support (or wrapper helper) for parallel coding workers and return `{ workdir, output_path, branch }` cleanly to RCs.
- [ ] **P3.3:** Add jailed read-only `bus_artifact_get` MCP tool so Gemini Web / remote RCs can read final reports (`00-FINAL.md`) and deliverables safely.
- [ ] **Verify:** Run `go test -race ./...` and `go vet ./...` cleanly after each milestone.
