# Orca CLI contract for this coordinator

Use the Orca executable resolved by the current environment. In an Orca-managed terminal this is normally `orca`.

## Inspect

```powershell
orca agent installed --json
orca agent list --json
```

`agent installed` lists launchable CLIs. `agent list` also shows existing chat sessions such as `antigravity`.

## Supervised run

```powershell
orca orchestration run-create --environment local --objective "..."
orca orchestration task-create --environment local --spec "..."
orca orchestration task-create --environment local --spec "..." --deps '["<task_id>"]'
orca orchestration task-list --environment local --ready --brief
orca orchestration worker-start --environment local --task <task_id> --worktree new-child --name <worker-name> --agent <agent-id>
```

Use `--model <model-id>` and `--effort low|medium|high|xhigh` only for agents that support those options. Antigravity supports both. OpenCode requires an existing worktree, a verified execution-host CLI, and an available model, while its effort option is unsupported. Keep the model ID compatible with the selected agent.

For OpenCode, discover exact provider model IDs before dispatching:

```powershell
opencode models deepseek
opencode auth list
```

Use a discovered ID such as `deepseek/deepseek-flash` or `deepseek/deepseek-v4-pro` only when the current output confirms it is available.

For a long worker prompt, save it as a file and use `--spec-file <path>`. Do not put credentials in the file.

## Follow-up, evidence, and cleanup

```powershell
orca orchestration worker-read --dispatch <dispatch_id>
orca orchestration send --to dispatch:<dispatch_id> --subject "补充验证" --body-file <message-file>
orca orchestration reply --id <message_id> --body "..."
orca orchestration worker-list --environment local --json
orca orchestration worker-release --environment local --dispatch <dispatch_id> --json
```

Do not poll for completion. A supervised worker reports `worker_done`, and Orca wakes the coordinator. After final acceptance, always release settled workers with `worker-release` (and remove any merged `new-child` temporary worktrees/branches) before reporting completion.

## Worker return format

```text
状态：完成 / 部分完成 / 阻塞
产出：
- 文件路径
- 关键变更

验证：
- 命令
- 实际输出或状态码

未解决：
- 明确列出缺口

建议：
- 只写下一步确实需要的动作
```

A report is accepted only when its evidence matches the task's completion criteria.
