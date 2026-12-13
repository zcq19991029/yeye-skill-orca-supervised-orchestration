---
name: orca-supervised-orchestration
description: Use when the user wants the main chat to supervise multiple Orca sessions, choose different agents or models by task difficulty, run parallel work, receive worker results, or complete staged review and acceptance.
---

# Orca Supervised Orchestration

The current main chat is the captain. It understands the user's goal, asks for missing routing choices when needed, creates a dependency-aware task plan, assigns each task to the chosen agent and model, receives evidence, and performs final acceptance.

Use this skill for multi-agent work. Complete a small self-contained request directly instead of creating unnecessary workers.

## User-controlled routing

The user may specify an agent, a model, a surface, an effort level, a worktree, or a role in the current conversation. Those choices override every default.

When the user has not specified a route and the work needs more than one capability, show a short routing table in the main chat and ask for the missing choice once. The table should contain task role, agent, model, interface, worktree, and reason. Do not ask when the project routing file already resolves the choice.

Read routing in this order.

1. Explicit choices in the current user request.
2. Project-local `.orca/agent-routing.yaml` when present.
3. The user-level template at `references/agent-routing.yaml`.
4. The defaults below.

The model name in the routing file is a user-facing preference. Before dispatching, resolve it against the selected Agent's available model IDs. Do not invent provider model IDs. If a preferred model is unavailable, report the exact discovery result and ask the user to select a replacement when the difference affects quality.

## Default role map

These defaults reflect the user's current preference and remain configurable.

| Role | Default Agent | Default model preference | Typical work |
| --- | --- | --- | --- |
| Captain and main session | `antigravity` | Gemini Neon | Main conversation, overall planning, complex decisions, final coordination |
| Complex work | `antigravity` | Gemini Neon or user-selected high-capability model | Architecture, difficult diagnosis, cross-file integration, independent final review |
| Backend implementation | `codex` | User-selected Codex model | Backend code, database-facing implementation, integration tests |
| Image and visual production | `codex` | User-selected Codex model plus the relevant image skill | Image generation, visual assets, image QA, production packaging |
| Medium implementation | `opencode` | User-selected DeepSeek Pro profile | Bounded code changes, focused refactors, test repair |
| Routine and mechanical work | `opencode` | DeepSeek Flash or a user-selected H-prefixed light model | Search, inventory, extraction, repetitive edits, static checks, narrow tests |

OpenCode uses its existing provider configuration. Discover available DeepSeek models with `opencode models deepseek`. The known local profiles may include `deepseek/deepseek-flash` and `deepseek/deepseek-v4-pro`, but the current command output is authoritative.

Antigravity is the Google/Gemini chat Agent in Orca. `orca agent installed` lists launchable CLIs, while `orca agent list` also reveals existing Antigravity chat sessions. Do not infer that Gemini is absent from the CLI-only list.

DSH is not a fallback and must not be installed or reintroduced. The routing ideas below are borrowed from public DSH orchestration projects while execution remains in Orca.

## Pre-dispatch gate with `$orca-deep-ask`

When `$orca-deep-ask` is invoked alongside this skill (such as when the user enables「开局先做深度追问」in `yeye-agent-router`):

1. **Hard Stop Gate before dispatch**: Do NOT create an Orca Run, split tasks, or start any Worker until the captain completes `$orca-deep-ask` stages 1–4 and receives explicit user confirmation.
2. **Execute all 6 rules intact (zero self-exemption)**:
   - Set an ambitious, first-principles goal (no minimal patch / band-aid framing);
   - Restate the user's goal and core problem in your own words first without executing;
   - Ask strictly **one question at a time** to uncover how the user decides, where they get information, and how they verify results;
   - Present **8–12 expert domain terms** by default (unless the user explicitly asks to skip) and rewrite the requirement in precise professional language;
   - Make the task **deeper rather than larger**: bind **primary sources**, **concrete methods/tools**, and **objective evidence** to concrete files, commands, or metrics in the current project.
3. **Pass depth into every Worker**: After user confirmation, embed the rewritten spec, primary sources, methods/tools, and objective evidence criteria directly into each Worker specification.
4. **Evidence Coverage Matrix acceptance**: Map every claim to verifiable evidence (never accept bare「已完成」; explicitly tag any untested item as `[未验证]`). Do not propose creating a new Skill unless the user explicitly asks.

## Supervised lifecycle

Use the Orca Run, Task, and Dispatch records as the coordination state.

1. Confirm the goal and choose or load routing.
2. Split only meaningful, non-overlapping work.
3. Create one Run and atomic Tasks with explicit dependencies.
4. Assign one owner to each Task.
5. Start ready Tasks with `worker-start`.
6. Use `new-child` worktrees for concurrent edits. Use `current` for read-only analysis or disjoint files.
7. Let `worker_done` wake the captain. Do not write polling or watch loops.
8. Start the next ready Tasks after checking the evidence.
9. Keep implementation and final review on separate owners when the task is high risk.
10. Complete acceptance in the captain session and report files, commands, results, and open issues.
11. **Mandatory cleanup after acceptance**: release every settled supervised worker terminal via `orca orchestration worker-release --dispatch <dispatch_id>` and confirm with `orca orchestration worker-list` that no `reclaimable` workers remain. If `new-child` worktrees or temporary branches were created, merge verified changes first and remove the temporary worktrees/branches so the workspace stays clean.

Orca supports multiple chat sessions, child worktrees, dependency-aware Tasks, worker follow-up, `worker-read`, durable orchestration messages, and automatic wake-up after a supervised worker reports. A worker completion does not merge code automatically.

## Quality gates

For a substantial change use the sequence requirements, implementation, verification, review, and integration. A review worker must not approve its own implementation. Reassign a failed or blocked Task to a focused follow-up worker with the saved evidence instead of restarting the whole Run.

Keep nested delegation disabled by default. The captain owns the top-level plan, and workers receive one coherent Task. This keeps token usage bounded and prevents duplicate reports.

## Worker specification

Each worker receives a self-contained spec containing:

- goal and deliverable
- input files or directories
- permitted edit scope
- selected Agent and model preference
- dependencies and assumptions
- required checks
- return format

The return format is:

```text
状态：完成 / 部分完成 / 阻塞
产出：文件路径和关键变更
验证：实际执行的命令和观察到的输出
未解决：明确缺口、阻塞和未验证项目
下一步：只写确实需要的动作
```

Keep credentials, student data, API keys, and private tokens out of specs and reports. Do not publish, push, delete, move, or change production data unless the user authorized that action.

Read [references/agent-routing.yaml](references/agent-routing.yaml) for the editable role table, [references/cli-contract.md](references/cli-contract.md) for exact Orca commands, and [references/plugin-evaluation.md](references/plugin-evaluation.md) when deciding whether a visual panel is worth adding.
