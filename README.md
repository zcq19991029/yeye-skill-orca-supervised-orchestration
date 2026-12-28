# Orca 原生对话协作

在用户选定的 Orca 窗口中使用 $orca-supervised-orchestration。简单任务直接做，复杂任务按实际依赖分工。主助手复用现有结论，向执行中的同一负责人补充变化，阶段验收后立即释放合格的临时助手。

## 使用

在夜夜 Agent 工作台的 Skill 管家安装或更新本仓库的技能。回到工作台，设置角色并复制协作指令，粘贴到原生对话。例如「优化成绩页桌面与移动布局，后端接口已确认，只改界面并复测」。仅在用户同时启用 $orca-deep-ask 时先完成深度追问。

- [入门与换窗](references/beginner-guide.md)
- [调度规则](SKILL.md)
- [角色能力示例](references/agent-routing.yaml)
- [插件与原生派工命令](references/cli-contract.md)
- [插件边界](references/plugin-evaluation.md)
- [设计参考](references/public-inspiration.md)

后续对话可复用项目允许写入的状态记录。保留上下文的效果取决于助手执行和项目变动，不能保证固定的额度节省比例。更新以本仓库 main 分支为准。
