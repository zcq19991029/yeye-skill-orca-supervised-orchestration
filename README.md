# orca-supervised-orchestration · Orca 主控监督与多 Agent 路由编排

> 让当前主聊天窗口成为「总控舰长（Captain）」，按任务难度自动路由到不同 Agent 与模型（如 Antigravity / Codex / OpenCode），在独立工作树中并行派发 Worker、接收实证结果、分阶段复核验收，并在收尾时自动清理 Worker 终端与临时分支。

---

## 一、适用场景与解决的痛点

当你面对一个跨前后端、多模块、需要并行推进的大型开发或排查任务时，单会话往往力不从心：

1. **所有活都塞在一个会话里，上下文很快爆掉、越写越糊涂**
   - **真实场景**：需要同时改后端数据库接口、写前端页面、做全量回归测试，还要做独立代码审查。单会话来回切换，AI 经常改了后面忘了前面。
   - **本 Skill 解法**：主控把大目标拆成互不重叠的原子任务（Task）与依赖关系（Run），用 `new-child` 子工作树让多个 Worker 并行施工，各干各的、互不踩文件，完成后由 `worker_done` 自动唤醒主控汇总验收。

2. **简单活浪费顶级贵模型，复杂活又派给了弱模型**
   - **真实场景**：全局搜索替换、机械改文案这类脏活累活也在消耗最贵的模型额度；而复杂的架构诊断或数据库迁移却需要高能力模型坐镇。
   - **本 Skill 解法**：内置**用户可控的路由表**（`references/agent-routing.yaml`），按角色分配最合适的 Agent 与模型（如：复杂架构与最终验收用 Antigravity/Gemini，后端与图像生产用 Codex，中等改造用 OpenCode DeepSeek Pro，机械排查用轻量模型），且用户在对话中随口指定的路由永远拥有最高优先级。

3. **子代理“自己改自己审”，干完留下一堆僵尸终端和脏分支**
   - **真实场景**：Worker 说“我改完了且自测通过”，结果根本没合并或留了一堆未释放的终端和孤儿 worktree。
   - **本 Skill 解法**：强制「实现与最终审查分离」、统一 5 行实证回报格式（状态/产出/验证/未解决/下一步），并内置**强制收尾清理门槛**：验收完成后必须通过 `worker-release` 释放所有 Worker 终端，合并验证通过的分支并清理临时 worktree。

---

## 二、核心能力与执行流程

本 Skill 以 Orca 原生 Run / Task / Dispatch 为状态底座，完整生命周期如下：

1. **路由确认与前置门控**
   - 按「当前对话显式指定 → 项目 `.orca/agent-routing.yaml` → 用户模板 `references/agent-routing.yaml` → 默认角色表」顺序解析路由。
   - 若同时启用了 `$orca-deep-ask`（如在面板开启「开局先做深度追问」），主控必须先走完深度追问并获用户确认，**确认前严禁建 Run 或派 Worker**。
2. **拆解原子任务与依赖关系**
   - 只拆分有意义、文件边界不重叠的任务；小而独立的任务直接完成，不为了编排而编排。
   - 创建 1 个 Orca Run 和带显式依赖的原子 Tasks，每个 Task 指定唯一负责人。
3. **派发 Worker 与并行施工**
   - 并发编辑使用 `new-child` 独立工作树；只读分析或不重叠文件可使用 `current`。
   - 每个 Worker 收到完整的自包含 Spec（目标、输入文件、允许编辑范围、Agent/模型、依赖假设、必跑检查项、回报格式）。
   - 严禁主控写轮询脚本死等，统一由 `worker_done` 自动唤醒主控。
4. **分阶段验收与独立复核**
   - 主控核查 Worker 回传的命令与真实输出，拒绝空口“已完成”。
   - 高风险任务遵循「需求 → 实现 → 验证 → 独立审查 → 集成」，审查 Worker 不得审批自己的代码。
5. **强制清理收尾**
   - 验收完成后，执行 `orca orchestration worker-release --dispatch <dispatch_id>` 释放所有已结束的 Worker 终端，并用 `orca orchestration worker-list` 确认无 `reclaimable` 残留；合并已验证改动并删除临时 worktree/分支。

---

## 三、触发口令与真实对话示例

你可以直接复制下面的模板发给 AI：

### 示例 1：启动多 Agent 并行开发（让主控自动展示路由表）
```text
请使用 $orca-supervised-orchestration。
我要给当前项目同时完成三件事：
1. 后端新增成绩导出 API 与单测；
2. 前端新增导出按钮与进度弹窗；
3. 全仓库排查并修复遗留的 console.log。
请先给我一份任务拆分与 Agent/模型路由表，我确认后再创建 Run 并行派发 Worker。
```

### 示例 2：指定特定 Agent 与模型分工
```text
请使用 $orca-supervised-orchestration。
这个重构任务由你做主控（Captain）：后端核心逻辑派给 codex，静态扫描和文档同步派给 opencode，最后由你在主控做独立代码审查和验收。请开始规划。
```

### 示例 3：先深度对齐，再多 Agent 编排
```text
请同时使用 $orca-deep-ask 和 $orca-supervised-orchestration。
我想重构整个插件的通信与鉴权架构。请先按深度追问流程和我对齐专业规格，等我确认后再拆分子任务派发 Worker 施工。
```

---

## 四、目录结构说明

```text
orca-supervised-orchestration/
├── SKILL.md                         # 核心指令：路由优先级、默认角色表、监督生命周期、质量门控与强制清理规范
├── README.md                        # 本使用说明文档
├── agents/
│   └── openai.yaml                  # Agent 能力与配置声明
└── references/
    ├── agent-routing.yaml           # 可编辑的用户级默认角色-Agent-模型路由模板
    ├── beginner-guide.md            # 小白入门指南：从零上手 Orca 多 Agent 监督编排
    ├── cli-contract.md              # Orca 编排 CLI 精确命令手册（run/task/worker-start/worker-release 等）
    ├── plugin-evaluation.md         # 评估是否需要为编排增加可视化侧边栏面板的决策参考
    └── public-inspiration.md        # 借鉴开源多 Agent 路由思想的设计笔记
```

---

## 五、安装与更新方式

- **推荐方式（一键安装与更新）**：在 Orca 中打开侧边栏插件 **「夜夜 Agent 工作台 → Skill 管家」**，搜索 `orca-supervised-orchestration` 一键安装或拉取最新版本。
- **唯一最新标准（SSOT）**：本 GitHub 仓库为 `orca-supervised-orchestration` 的唯一权威源（Single Source of Truth）。所有路由规范与 CLI 契约更新均以本仓库 `main` 分支为准。
