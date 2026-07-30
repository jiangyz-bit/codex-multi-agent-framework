# Codex Multi-Agent Framework

一个面向 Codex 的轻量多 Agent 协作规范，用于统一任务拆分、风险分级、测试、审查和交付流程。

首版 Skill 已实现，保持一个 `SKILL.md` 和三份任务模板，不包含 Plugin、daemon、DAG
生成器或调度平台。

## 内容

```text
SKILL.md
templates/task-brief.md
templates/review-prompt.md
templates/run-status.md
```

完整设计见[轻量多 Agent 协作规范](docs/superpowers/specs/2026-07-31-multi-agent-delivery-framework-design.md)。

## 使用

### 1. Clone 仓库

每台电脑都从同一个私有 GitHub 仓库 clone，不要手工复制 Skill 文件。

Windows 示例：

```powershell
git clone https://github.com/jiangyz-bit/codex-multi-agent-framework.git D:\AI\codex-multi-agent-framework
```

macOS/Linux 示例：

```bash
git clone https://github.com/jiangyz-bit/codex-multi-agent-framework.git /absolute/path/codex-multi-agent-framework
```

### 2. 链接到用户级 Skills 目录

链接名称必须是 `multi-agent-delivery`。不需要修改全局 `AGENTS.md`。

Windows PowerShell：

```powershell
$skillRoot = Join-Path $env:USERPROFILE '.codex\skills'
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
New-Item -ItemType Junction `
  -Path (Join-Path $skillRoot 'multi-agent-delivery') `
  -Target 'D:\AI\codex-multi-agent-framework'
```

macOS/Linux：

```bash
mkdir -p ~/.codex/skills
ln -s /absolute/path/codex-multi-agent-framework ~/.codex/skills/multi-agent-delivery
```

如果目标链接已经存在，先确认它是否已经指向本仓库，不要直接覆盖。

### 3. 验证安装

Windows PowerShell：

```powershell
Test-Path "$env:USERPROFILE\.codex\skills\multi-agent-delivery\SKILL.md"
```

macOS/Linux：

```bash
test -f ~/.codex/skills/multi-agent-delivery/SKILL.md && echo "installed"
```

Windows 应返回 `True`，macOS/Linux 应输出 `installed`。然后新建一个 Codex 任务；
如果当前客户端尚未刷新 Skills 列表，重新打开 Codex。

### 4. 显式调用

在需要使用框架时直接说明任务，例如：

```text
使用 $multi-agent-delivery 处理这个任务。先判断 R0-R3，再按最小充分流程实现、验证和审查。
```

未显式调用时，Codex 按原有方式工作。小型 R0/R1 任务不会因为使用本 Skill
而自动进入完整多 Agent 流程。

### 5. 更新

在仓库中拉取最新 `main` 即可，junction/symlink 不需要重建：

```powershell
git -C D:\AI\codex-multi-agent-framework pull --ff-only
```

项目特有的架构、命令和长期约束仍放在项目自己的 `AGENTS.md`、
`ARCHITECTURE.md` 或模块级 `AGENTS.md` 中。
