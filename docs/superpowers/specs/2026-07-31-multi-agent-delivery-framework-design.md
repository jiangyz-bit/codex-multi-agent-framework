# 轻量多 Agent 协作规范

## 1. 问题与目标

### 1.1 要解决的问题

Codex 已经具备任务、子智能体、worktree、代码审查和 `wait_threads`。实际项目缺少的
不是更多 Agent 或新的调度能力，而是一套统一、轻量的决策边界：什么时候保持单 Agent，
什么时候启用完整协作；任务如何拆分；测试、审查和真实平台证据如何匹配风险；长任务
如何持续协调并在中断后恢复。

缺少这些边界时，容易出现：

- 任务拆得过细或过粗；
- 多个 Agent 修改同一 worktree；
- 小改动走不必要的完整安全流程；
- 完整测试矩阵重复运行；
- 审批弹窗被拆成很多次；
- 协调任务汇报后停止监听；
- 电脑重启后重复实施已经完成的工作。

### 1.2 目标

本规范的首要目标是在不降低交付质量的前提下提升有效并行度、减少等待和重复劳动，
压缩包含实现、验证、返工与恢复在内的端到端交付时间：

- R0/R1 保持快速路径，避免小改动承担完整流程成本；
- R2/R3 只并行 worktree、文件和接口边界相互独立的任务，缩短关键路径；
- 按 Focused、Milestone、Final 控制测试频率，避免重复运行完整矩阵；
- finding 才创建 Fixer，审批按验证波次合并，减少无效角色、交接和等待；
- 使用最小恢复记录，避免中断或重启后重复已经完成的工作。

本规范不以减少必要验证换取表面速度。高风险任务的单个步骤可能增加，但目标是降低
返工、冲突和恢复成本，缩短最终可交付结果的总周期。

本规范不再构建新的调度平台，只用少量统一约定让多 Agent 协作可以审查、整合和恢复。
它解决交付效率、协作一致性和可验证性，不改变模型能力，也不替代项目自身的产品与
技术架构。

## 2. 交付形式

首版只有四项内容：

```text
SKILL.md
templates/task-brief.md
templates/review-prompt.md
templates/run-status.md
```

安装为一个全局 Codex Skill。业务项目不需要引入框架代码，也不需要新增 YAML、Schema、常驻服务、Plugin 或后台 daemon。

项目需要长期执行时，可以在 git-ignored 目录保存一份 `run-status.md`；小任务不创建运行记录。

## 3. 适用范围与技术架构适配

### 3.1 适用范围

适合：

- 中大型软件项目；
- 多模块、monorepo 或多仓库项目；
- 前端、后端、移动端、native 和基础设施混合项目；
- 需要多个 Agent 并行实现和独立审查的项目；
- 有明确 Git、测试和交付边界的项目。

小改动仍可使用，但进入 R0/R1 快速路径，不启动完整多 Agent 流程。

本规范不负责替代产品和技术架构设计，也不自动操作需要人工授权的生产环境、账号或
外部业务流程。

### 3.2 架构适配原则

框架核心不绑定语言、框架或部署形态。每个项目在唯一 `ARCHITECTURE.md` 中说明：

```text
项目拓扑
仓库列表
领域/模块划分
依赖方向
公共契约
数据所有权
集成顺序
各领域验证命令
```

模块自己的技术栈、编码规范和命令写入对应目录的 `AGENTS.md`。task brief 只引用相关
章节，不复制这些内容。

### 3.3 常见架构

#### 单体应用

- 按业务模块或分层设置 Domain Lead；
- 共享文件较多时减少并行 writer；
- 模块测试后运行整应用集成测试；
- 公共基础层和数据模型改动提高风险等级。

#### 前后端分离

- 设置 Frontend、Backend 和 Contract/Integration 责任域；
- 先冻结 OpenAPI、GraphQL Schema、DTO 或等价契约，再并行实现；
- 使用 Schema、类型生成、contract tests 和联合 E2E 保证一致；
- 多仓库时分别固定 base SHA，里程碑记录一组交付 SHA。

#### 分布式或微服务

- 按服务或平台领域设置 Domain Lead；
- 固定 API、Proto、事件 Schema、数据所有权和依赖方向；
- 验证向前/向后兼容、migration、部署顺序、幂等、重试、超时和降级；
- 跨服务接口先由 architecture-change 或 contract task 冻结，普通 implementer 不得
  各自猜测。

#### 多仓库

- 每个仓库独立管理 base、delivery branch、worktree、验证和 push；
- Coordinator 的里程碑记录对应仓库 SHA 集合；
- 按契约和部署顺序逐仓库验收，不伪造跨仓库原子提交。

因此不为单体、前后端分离和分布式项目维护多套框架，只改变项目架构映射、模块命令和
contract tests。

## 4. 开始任务前的五项判断

协调 Agent 在派发前只回答五个问题：

1. 最终需要交付什么？
2. 哪些文件或模块允许修改？
3. 哪些工作有真实依赖，哪些可以并行？
4. 这个改动属于什么风险等级？
5. 哪些验证必须在真实平台执行？

五项判断的结论直接写入同一份简短 `task-brief.md`，然后派发，不再重复创建
architecture report、handoff 或另一份实施说明。

只有 R3 任务存在尚未确认的操作系统、SDK、签名或外部 API 承重能力时，才先写一份
短 feasibility note，记录要验证的假设、真实命令和结论。该 note 取代对应内容，
不得再复制回第二份架构文档。

## 5. 任务颗粒度

一个子任务应满足：

- 一个明确结果；
- 一组紧密相关文件；
- 一套可以独立运行的验收测试；
- 失败时可以独立修复或拒绝；
- reviewer 能一次完整理解。

以下情况应拆分：

- Windows 与 macOS 可以独立实现；
- 安全基础设施和业务接入混在一起；
- 文件范围不重叠且可以并行；
- 一个任务同时包含不同风险等级；
- diff 已大到 reviewer 难以一次理解。

以下情况不应拆分：

- 改动只有几行且属于同一行为；
- 拆分后需要频繁来回修改同一文件；
- install-state、migration、cleanup 等共享状态机存在严格顺序；
- 子任务协调成本大于实现成本。

## 6. 风险等级与流程

实际流程等级取以下最高值：

```text
项目最低等级、敏感路径等级、行为风险、变更规模
```

| 等级 | 示例 | 默认流程 |
| --- | --- | --- |
| R0 | 文案、注释、拼写、无行为格式调整 | 单 Agent、diff/格式检查 |
| R1 | 单模块小修复、测试补充、隔离 UI 调整 | focused test、相关 typecheck、一次轻量 review |
| R2 | 多文件行为、公共接口、持久化状态、依赖调整 | TDD、fresh implementer/reviewer、目标回归、0/0/0 |
| R3 | 安全、权限、删除、迁移、原生代码、签名、发布、跨平台 | 严格 TDD、真实平台证据、scoped review、fix/re-review、whole-branch review、完整矩阵 |

代码少不等于风险低：

- README 改错字是 R0；
- credential scanner 改一行正则是 R3；
- cleanup 改一行删除逻辑是 R3；
- Windows handle 改一个 flag 是 R3。

所有等级至少执行：

- 范围与基线检查；
- 保护用户已有修改；
- 与改动相关的最小验证；
- `git diff --check`；
- 如实报告未验证事项。

## 7. 多 Agent 使用规则

### 7.1 角色

默认只使用三个角色：

- **Implementer**：严格按 task brief 实现并验证；
- **Reviewer**：只读审查固定 diff；
- **Fixer**：只有 reviewer 发现问题时才创建。

R0 不创建子 Agent。R1 可由协调 Agent 实现并派一个轻量 reviewer。R2/R3 才使用完整 fresh Agent 分工。

### 7.2 并行

只有同时满足以下条件才并行 writer：

- 独立 worktree；
- 文件不重叠；
- 接口已经确定；
- 结果可以独立测试；
- coordinator 明确整合顺序。

无法满足时保持单 writer。不要为了让“子智能体面板看起来繁忙”而并行。

### 7.3 审查

- reviewer 不与 implementer 共用角色；
- review 范围固定为明确 base..head 或 patch；
- finding 才创建 fixer；
- fixer 修改后必须 fresh re-review；
- R3 和最终发布必须 whole-branch `0/0/0`；
- R0/R1 不机械执行完整安全审计。

### 7.4 大规模项目的一致性

几十或上百个 Agent 参与的大项目采用分层协作，不允许一个 coordinator 扁平管理所有
writer，也不要求每个 Agent 阅读整个项目。

#### 单一架构源

大项目只维护以下权威层级：

```text
用户需求
  -> 根 AGENTS.md
  -> 模块级 AGENTS.md
  -> 项目唯一 ARCHITECTURE.md
  -> task-brief.md
```

- 根 `AGENTS.md` 定义通用编码、Git、测试、安全和交付规则；
- 模块级 `AGENTS.md` 只补充该目录的局部约束；
- `ARCHITECTURE.md` 只维护一份，定义模块边界、依赖方向、公共接口和禁止事项；
- `task-brief.md` 只引用权威文件及章节，不复制架构内容。

派发任务时固定 base SHA 和架构文档 SHA。普通 implementer 不得静默修改公共接口或
架构边界；需要改变时必须创建独立 architecture-change 任务。进行中的任务只能明确
继续使用原架构版本，或者 rebase/replan，不能混用两个版本。

#### 分层协作

```text
Coordinator
  -> Domain Lead
       -> Implementer / Reviewer / Fixer
```

- Coordinator 管理里程碑、跨领域依赖、架构裁决和最终集成；
- Domain Lead 负责一个领域的任务拆分、文件所有权、局部验收和领域里程碑；
- Worker 只处理明确 task brief，不直接协调其他领域；
- reviewer 对固定范围给出结论，不承担调度职责。

上百个 Agent 指项目全周期累计规模，不代表同时启动上百个 writer。每个领域只并行
少量 worktree 独立、文件不重叠的任务。

#### 机器门禁

可以自动执行的规范不得只依赖 Prompt，必须复用项目已有命令或门禁：

- formatter、lint、typecheck；
- dependency boundary 和 forbidden imports；
- API、Schema 和跨模块 contract tests；
- package/build hygiene；
- `git diff --check`；
- 平台和发布验证。

R0/R1 不执行完整架构审查，但仍必须通过适用的机器门禁。公共接口、跨模块依赖及
R2/R3 改动增加架构一致性 review。

#### 分波集成

大项目不等待全部任务完成后一次合并：

1. Domain Lead 先形成并验收领域里程碑；
2. 运行领域测试和 contract tests；
3. Coordinator 按依赖顺序集成；
4. 每个集成波次运行跨模块验证；
5. 最终执行 whole-branch review。

## 8. 测试频率

测试只分三档：

1. **Focused**：每个子任务运行，覆盖直接行为。
2. **Milestone**：平台边界、状态机或产品集成闭环时运行。
3. **Final**：交付前运行完整矩阵。

小修复后不重复全仓矩阵。只有 finding 证明影响范围扩大时才升级验证。

## 9. Git 与 worktree

- 每个并行 writer 使用独立 worktree；
- 临时分支可以有 checkpoint commit；
- 临时分支不 push；
- coordinator 验收后整合；
- 项目要求单提交时，在最终交付前 squash；
- final review 后不得暗改；
- 不覆盖用户 dirty/untracked 文件；
- 禁止 force push 和破坏性 Git。

## 10. 审批处理

- 普通 sandbox-safe 命令不请求额外权限；
- Windows、WSL、跨卷、签名等操作按一个验证波次合并；
- 同一波最多一个明确审批请求；
- 被拒绝或中止后不循环弹窗；
- 不申请通用 PowerShell、WSL 或管理员永久授权；
- Codex 权限弹窗需要用户操作时，只提醒一次。

## 11. 协调与监听

外部 Codex 任务只用 `wait_threads` 监听：

- 使用最新 cursor；
- 使用阻塞等待，不用 `timeoutMs: 0` 快照冒充监听；
- active 且无新事项时不发例行消息；
- approval、ruling、failure、completion 才处理；
- 普通 in-scope 修复由 coordinator 自动发送 follow-up；
- 用户消息中断等待后，从最新 cursor 恢复；
- 协调 Agent 不在普通进度汇报后结束监听。

## 12. 最小恢复记录

只有持续时间较长、跨多个 Agent 的任务才创建 `run-status.md`，记录：

```text
目标
基线与分支
当前里程碑
已完成 SHA
正在运行的任务/thread/cursor
未完成验证
需要用户裁决的事项
```

电脑或 Codex 重启后先读取这份记录和 Git 状态，不重新实施已有 SHA 的工作。

## 13. 三份模板

### task-brief.md

只包含：

- 目标；
- 基线；
- 允许文件；
- 禁止范围；
- RED/GREEN；
- 验收标准；
- commit/push 边界。

`task-brief.md` 同时承载开始任务前五项判断的结论。默认只维护这一份任务说明，
不得再创建内容重复的 architecture、implementation 或 handoff 文档。

### review-prompt.md

只包含：

- 固定审查范围；
- 需求摘要；
- 必跑验证；
- Critical/Important/Minor 输出格式；
- 不允许修改代码。

### run-status.md

只用于跨回合恢复，不记录冗长过程或重复命令输出。

## 14. 使用流程

```text
理解目标
  -> 判断 R0-R3
  -> 划分少量可独立验收任务
  -> 必要时并行 implementer
  -> focused tests
  -> 按风险 review
  -> finding 才 fixer/re-review
  -> milestone/final tests
  -> coordinator 验收、整合、交付
```

## 15. 验收标准

轻量框架完成需证明：

1. 小型 R0/R1 任务不会启动完整多 Agent 流程。
2. 一行敏感改动可以提升到 R3。
3. 并行 writer 不共享 worktree 或重叠文件。
4. 完整矩阵不会在每个小修复后重复执行。
5. finding 才创建 fixer。
6. 平台验证每波最多一个审批。
7. coordinator 使用 `wait_threads`，不使用定时轮询。
8. 重启后可从最小 `run-status.md` 和 Git 状态恢复。
9. T15R/T16 可以按此规范继续执行。

## 16. 首版边界

首版不做 Plugin、不做配置 Schema、不做自动 DAG 生成器、不做 worktree 管理器、不做测试调度器、不做后台服务。

如果未来多个项目反复证明同一个手工步骤仍是瓶颈，再单独增加一个最小脚本；没有真实重复痛点前不新增自动化。
