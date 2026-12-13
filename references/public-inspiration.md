# 公开项目借鉴记录

本 Skill 借鉴公开项目的设计思想，不安装 DSH，也不把 DSH 作为运行依赖。

## dsh-agent-teams

项目地址：<https://github.com/NanmiCoder/dsh-agent-teams>

借鉴的内容：

- 主会话作为 captain，统一创建团队、分配任务和汇总结果
- Task 有明确 owner 和依赖关系
- 空闲成员领取 ready Task，避免多个成员重复认领
- 成员之间可以直接发送消息
- 失败任务可以接管、重派和继续
- 用 requirements、implementation、verification、review、integration 组成质量门
- 保存团队状态和历史记录，支持恢复
- 默认禁止无限嵌套子代理，控制递归深度和上下文消耗

在 Orca 中对应 Run、Task、Dispatch、worker_done、worker-read、send 和 reply。

## dsh-multi-model-orchestrator

项目地址：<https://github.com/ToxicantX/dsh-multi-model-orchestrator>

借鉴的内容：

- 专业 Agent 作为可复用角色保存
- Agent ID、职责、模型和推理等级分开配置
- 主 Agent 负责产品目标、任务拆分、依赖等待、集成和最终验收
- 只有有意义且可以独立验收的工作才创建 child
- 同一 Session 启动后保存当时的 Agent 配置，避免中途路由漂移

在本 Skill 中，用户当前消息优先于项目配置，项目配置优先于用户级默认表。

## DeepSeek Harness 官方 Agent API

文档地址：<https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/core/agent/README.md>

可借鉴的概念包括创建或恢复 Agent、继续发送消息、取消工作、等待空闲状态和保留 parent fork 的上下文来源。Orca 已提供对应的会话和编排入口，因此本 Skill 只采用这些概念，不复制 DSH 的运行时实现。
