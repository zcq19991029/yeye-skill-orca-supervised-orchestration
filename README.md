# Orca Supervised Orchestration

这是一个给 Codex 使用的多 Agent 协作 Skill。它把一个复杂任务交给主会话统一安排，再把不同类型的工作分给不同 Agent 和模型。

## 用一句话理解

主会话负责想清楚目标、拆任务、安排人、检查结果。子 Agent 负责一件具体的工作，完成后把文件、命令和实际结果发回主会话。

## 默认分工

| 工作 | 默认 Agent | 默认模型偏好 |
|---|---|---|
| 主会话和复杂判断 | Antigravity | Gemini Neon |
| 后端实现 | Codex | 用户指定的 Codex 模型 |
| 生图和视觉任务 | Codex | 用户指定的 Codex 模型 |
| 中等局部实现 | OpenCode | DeepSeek Pro |
| 普通机械工作 | OpenCode | DeepSeek Flash |
| 轻量检索 | OpenCode | 用户指定的 H 开头轻量模型 |

这些只是默认值。用户在当前对话中指定 Agent 或模型时，以当前对话为准。项目也可以放置 `.orca/agent-routing.yaml` 覆盖默认分工。

## 它能做什么

- 把任务拆成有依赖关系的 Task
- 让互不冲突的 Task 并行执行
- 给每个 Task 指定唯一负责人
- 让不同 Task 使用不同 Agent 和模型
- 子 Agent 完成后自动把结果回传给主会话
- 让主会话检查实现、测试和最终复核
- 对失败任务进行定向补派
- 保留 Orca 的 Run、Task、Dispatch 和工作树状态

## 为什么叫 supervised orchestration

`supervised` 表示主会话始终负责监督、验收和汇总。`orchestration` 表示它负责安排多个 Agent 的顺序、依赖和并行关系。这个名称比只强调“多 Agent”更准确，因为本 Skill 的重点是主会话统筹全流程。

## 小白使用方法

在主会话直接说：

```text
请使用多 Agent 协作完成这个任务。
主会话用 Gemini Neon。
后端交给 Codex。
普通检索和机械工作交给 OpenCode 的 DeepSeek Flash。
局部实现交给 OpenCode 的 DeepSeek Pro。
完成后由主会话验收并汇总。
```

如果没有指定模型，Skill 会读取项目配置。配置无法判断时，主会话会给出一张简短选择表，再继续执行。

## 任务完成标准

主会话不会只根据“完成了”这句话结束任务。它还要核对修改文件、执行命令、实际输出、未解决问题，以及最终复核是否由不同 Agent 完成。

## 借鉴来源

设计参考了公开的 DeepSeek Harness 多 Agent 项目，包括 captain 统筹、依赖任务、持久成员、直接消息、任务质量门和可恢复执行。执行入口仍然是 Orca 的 Run、Task、Dispatch 和 worker 回传机制。

- [dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams)
- [dsh-multi-model-orchestrator](https://github.com/ToxicantX/dsh-multi-model-orchestrator)
- [DeepSeek Harness Agent API](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent/README.md)

逐项借鉴记录见 `references/public-inspiration.md`。

## Skill 还是插件

当前保留 Skill 作为核心最方便。Skill 能处理主会话的上下文判断、模型路由、Run、Task、依赖、worker 回传和最终验收。

以后可以增加一个 Orca `worker-panel` 插件作为可视化层。插件接口已经支持显示当前工作区的 Agent、状态、会话和任务标题，也能监听 Agent 状态变化和保存路由配置。插件接口目前没有完整替代 Run、Task、worker-start 和 worker_done 的编排能力，模型参数也不能在所有 `agent.launch` 调用中直接指定，所以插件适合显示和配置，Skill 继续负责真正的派活和验收。

详细评估见 `references/plugin-evaluation.md`。

## 验证

OpenCode 当前已验证可用的模型包括：

```text
deepseek/deepseek-flash
deepseek/deepseek-v4-pro
```

本目录中的 Skill 文件已通过 Codex Skill 结构校验。
