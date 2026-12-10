# Platform Adapters (v2 Tiered Multi-Agent Research Skill)

How to wire the skill's **3 logical operations** (`SPAWN`, `FOLLOW_UP`, `SPAWN_FRESH`) and **3 model tiers** (`tier:top`, `tier:mid`, `tier:fast`) across 6 multi-agent harnesses.

---

## 1. Google Antigravity (`agy` / Antigravity App)

Antigravity supports native per-call model tiering and direct conversation messaging out of the box.

- **Orchestrator (`tier:top`)**: Main conversation on a frontier/pro model.
- **`SPAWN` (`tier:fast`)**:
  ```json
  invoke_subagent({
    "TypeName": "self",
    "Role": "Benchmarks Researcher",
    "Model": "flash",
    "Prompt": "<Research Subagent Prompt>"
  })
  // Save returned conversationId as handle
  ```
- **`FOLLOW_UP` (warm handle)**:
  ```json
  send_message({
    "Recipient": "<conversationId>",
    "Message": "<Follow-Up / Steering Prompt>"
  })
  ```
- **`SPAWN_FRESH` (blind source checker / red-teamer)**:
  - Mechanical Source Checker: `invoke_subagent(TypeName="research", Role="Source Checker B1", Model="flash_lite", Prompt=...)` (or `"flash"` if pages are complex; note `research` is read-only—use `"self"` if the checker needs web fetch + file write).
  - Adversarial Red-Teamer: `invoke_subagent(TypeName="self", Role="Adversarial Red-Teamer", Model="pro", Prompt=...)`.
- **Optional `/swarm` mode**: When a user explicitly starts `/swarm`, use `swarm(action="add", name="angle-1", model="...", brief=...)`, steer workers via `@angle-1` on the shared board, and switch a waiting worker's model via `swarm(action="model", ...)`.

---

## 2. Claude Code

Claude Code supports dynamic per-call model selection, Markdown agent definitions (`.claude/agents/`), and stateful resumption/messaging via `SendMessage`.

- **Orchestrator (`tier:top`)**: Main session on `opus`.
- **`SPAWN` (`tier:fast`)**: Call the `Agent` tool with `model: "haiku"` (or reference a `.claude/agents/research-worker.md` subagent) and save the returned `agentId`.
- **`FOLLOW_UP` (warm handle)**:
  ```json
  SendMessage({
    "to": "<agentId>",
    "message": "<Follow-Up / Steering Prompt>"
  })
  ```
  *(Note: Since Claude Code `v2.1.77`, `SendMessage` replaces the removed `resume` parameter on `Agent` and automatically resumes the subagent's saved `agent-{agentId}.jsonl` transcript.)*
- **`SPAWN_FRESH`**: New `Agent` call with no prior `agentId` (`model: "haiku"` for Source Checkers, `model: "sonnet"` or `"opus"` for Adversarial Red-Teamer).

### Optional `.claude/agents/` 3-Worker Setup
Create 3 reusable agent files so model routing and tool restrictions are enforced automatically:

```markdown
<!-- .claude/agents/research-worker.md -->
---
name: research-worker
description: Bounded evidence-first angle researcher for multi-agent research.
tools: WebSearch, WebFetch, Read, Write
model: haiku
---
Follow the assigned research angle strictly. Every claim requires a verbatim excerpt and primary URL.
```

```markdown
<!-- .claude/agents/source-checker.md -->
---
name: source-checker
description: Blind URL-fetching grounding checker for atomic claim batches.
tools: WebFetch, WebSearch, Write
model: haiku
---
Fetch each cited URL directly and grade groundedness strictly from live page text. Never verify from memory.
```

```markdown
<!-- .claude/agents/adversarial-verifier.md -->
---
name: adversarial-verifier
description: Independent blind red-team falsifier for high-stakes research claims.
tools: WebSearch, WebFetch, Read, Write
model: sonnet
---
Actively try to disprove, qualify, or find newer counter-evidence for each claim.
```

---

## 3. OpenCode

OpenCode assigns custom models per subagent in `.opencode/agents/<name>.md` (or `opencode.jsonc`) and supports stateful follow-up by passing the returned `task_id` back into subsequent `task` calls.

- **Orchestrator (`tier:top`)**: Primary session on your top-tier model.
- **`SPAWN`**: Invoke `task` targeting `research-worker` → capture returned `task_id`.
- **`FOLLOW_UP`**: Call `task` again passing the saved `task_id` to continue that child session with warm context.
- **`SPAWN_FRESH`**: Call `task` targeting `source-checker` or `adversarial-verifier` **without** passing any `task_id`.

### Recommended `.opencode/agents/` Config (3 Reusable Tiers)
```markdown
<!-- .opencode/agents/research-worker.md -->
---
description: Fast angle researcher producing atomic claim tables with primary URLs
mode: subagent
model: <provider>/<fast-model-id>
---
Stay within your assigned angle. Every factual claim must include a verbatim excerpt and URL.
```

```markdown
<!-- .opencode/agents/source-checker.md -->
---
description: Blind URL-fetching mechanical source verifier
mode: subagent
model: <provider>/<fast-model-id>
---
Fetch every cited URL directly and verify exact claim groundedness. Never rely on memory.
```

```markdown
<!-- .opencode/agents/adversarial-verifier.md -->
---
description: Independent red-team falsifier for load-bearing and contested claims
mode: subagent
model: <provider>/<mid-or-top-model-id>
---
Actively search for counter-evidence, newer benchmarks, and hidden caveats to challenge every claim.
```

---

## 4. Hermes Agent (Nous Research)

Hermes supports isolated parallel subagents via `delegate_task`, **live mid-flight steering**, and heterogeneous model routing via `model_map` / `profile_routes` (e.g., `advanced-delegation` plugin).

- **Orchestrator (`tier:top`)**: Main Hermes session on your top-tier model.
- **`SPAWN` (`tier:fast`)**: Call `delegate_task` routed to a fast model/profile → capture `subagent_id` (e.g., `sa-0-...`).
- **`FOLLOW_UP` / Mid-Flight Steering**:
  ```json
  delegate_task({ "action": "list" })

  delegate_task({
    "action": "steer",
    "subagent_id": "sa-0-1a2b3c4d",
    "message": "<Follow-Up / Steering Prompt>"
  })
  ```
- **Caveat**: Hermes subagents are **transient** (tied to the live parent session). Use `action: "steer"` for **in-flight** redirection or adding constraints while the worker is still running; once a worker exits, spawn a targeted follow-up task referencing its saved markdown file.
- **`SPAWN_FRESH`**: New `delegate_task` call routed via `model_map` (`fast` for Source Checkers, `mid`/`strong` for Adversarial Red-Teamer).

---

## 5. DeepSeek Harness (`dsh`)

DeepSeek Harness (`@deepseek-ai/dsh-subagent` + `@deepseek-ai/dsh-tool-subagent-control`, plus optional Agent Teams plugin) supports both running steering and waking idle agents.

- **Orchestrator (`tier:top`)**: Primary router/orchestrator session.
- **`SPAWN` (`tier:fast`)**: `dsh_spawn` (async parallel) or `dsh_task` (sync), configured with a fast/lower-tier worker model.
- **`FOLLOW_UP` / Steering**:
  - `send_message` (or `dsh_followup`): injects a directive into a running subagent's next step, or wakes an idle subagent for a follow-up turn.
  - Built-in safety benefit: peer/orchestrator messages are explicitly prefixed (`Agent <sender> sent a message:`), keeping user vs. orchestrator instructions distinguishable.
  - Control utilities: `list_agents`, `wait_agent`, `interrupt_agent`.
- **`SPAWN_FRESH`**: Fresh `dsh_spawn` handle for blinded Source Checkers (`tier:fast`) and Adversarial Red-Teamer (`tier:mid`/`tier:top`).

---

## 6. OpenClaw (Legacy / Fallback Adapter)

For environments using `sessions_spawn` without stateful follow-up messaging:

- **`SPAWN` / `SPAWN_FRESH`**: `sessions_spawn` with per-session model config if supported.
- **`FOLLOW_UP` fallback**: Spawn a narrow follow-up subagent whose prompt points directly to `research/[topic]/angles/[angle].md` and asks it to patch only the specified claim rows.
