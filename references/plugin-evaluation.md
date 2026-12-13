# Skill 和 Orca 插件怎么分工

## 结论

当前阶段保留 Skill 作为核心，插件作为可选的显示层。这样最方便，也最符合 Orca 已有接口。

## Skill 负责什么

- 理解用户目标
- 询问或读取 Agent、模型和角色配置
- 创建 Run、Task 和依赖关系
- 生成完整的 worker spec
- 选择 Codex、OpenCode、Antigravity 和具体模型
- 接收 `worker_done`
- 处理补派、复核和最终验收

这些动作需要主会话的上下文判断。Skill 可以直接指导主会话使用 Orca 的编排命令。

## 插件适合什么

Orca 的插件接口已经能做到以下事情：

- 读取当前工作区的 Agent、状态、会话和 Task 标题
- 监听 `agent.status.changed`
- 显示实时工作状态、等待状态、阻塞状态和完成状态
- 保存用户自己的路由配置
- 打开工作区、任务视图和 Agent 会话
- 提供一个可视化的角色、Agent、模型偏好配置表

## 当前插件接口的限制

插件的 `agent.launch` 接口可以指定工作区、Agent 和提示词，但没有通用的模型参数。插件接口也没有直接替代 Orca `run-create`、`task-create`、`worker-start` 和 `worker_done` 的完整任务编排 API。

因此，插件可以显示路由选择和任务状态，也可以保存用户选择。真正的模型路由、依赖编排和验收仍由主会话 Skill 执行更可靠。

## 推荐的后续插件

如果以后确实需要可视化，再制作一个 `worker-panel` 插件，第一版只做：

1. 角色、Agent、模型偏好表
2. 当前工作区 Agent 状态面板
3. 任务标题、负责人和状态
4. 复制当前路由配置和 worker spec
5. 打开 Orca 内置任务视图

插件不直接保存 API Key，不自己实现模型调用，也不绕过 Orca 的权限和确认流程。
