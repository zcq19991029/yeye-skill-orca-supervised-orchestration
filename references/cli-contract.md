# 调度命令

优先使用 Orca 当前环境指定的可执行文件。下文以 orca 代称。用本机 --help 核实参数，按需查看 agent installed 和 agent models --agent <id>。不支持 --effort 时省略该参数，明确要求的档位不可用时先说明。

## 插件派工

从用户粘贴的配置读取脚本路径和路数，在当前项目根目录用 Node 24 执行。模型须解析成实际可用 ID。命令仅示意，传参时按平台安全引用，任务正文不含敏感信息。

    node "<脚本路径>" <路数> --agent <id> --model <id> --effort <档位> --task-title "<短标题>" --spec "<精简任务>"

QUEUED 表示进程仍在排队。START_UNCONFIRMED 先查 worker-list，确认真实状态。脚本不可用时报告阻塞，不改用原生方式绕过限流。

## 增量消息与回收

    orca orchestration worker-show --dispatch <id> --json
    orca orchestration send --to dispatch:<id> --type handoff --subject "本轮补充" --body "<仅新增要求和验收变化>"
    orca orchestration worker-list --json
    orca orchestration worker-release --dispatch <id> --json

只向仍在执行且身份匹配的助手发送补充。发送成功不代表任务完成，验收时检查新增要求是否落实。不要向已结束的 dispatch 发送补充以免产生新任务。仅对验收通过且可回收的本次助手执行最后一条命令，再用 worker-show 核实。

## 仅限未提供插件入口时

```powershell
orca orchestration run-create --environment local --objective "..."
orca orchestration task-create --environment local --spec "..."
orca orchestration task-create --environment local --spec "..." --deps '["<task_id>"]'
orca orchestration task-list --environment local --ready --brief
orca orchestration worker-start --environment local --task <task_id> --worktree new-child --name <worker-name> --agent <agent-id>
```

原生命令不会进入插件队列。按实际权限选择工作树，独立工作树完成后核实合入结果。
