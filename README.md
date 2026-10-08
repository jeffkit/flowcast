# flowcast

> ## ⚠️ 本项目已废弃（Deprecated）——请改用 [Plaita](https://github.com/jeffkit/plaita)
>
> **flowcast 已停止演进**，编排能力已迁移到 **Plaita**。新项目请直接采用 Plaita；仍在使用 flowcast 的项目建议尽快迁移。
>
> - **Plaita 仓库**：<https://github.com/jeffkit/plaita>
> - 迁移决议与背景：[ADR-2026-08-27 编排收敛到 plaita](https://github.com/jeffkit/infra4agent/blob/main/docs/ADR-2026-08-27-orchestration-converge-on-plaita.md)
> - 为什么迁移：Plaita 以 `@flow` 声明式源码为权威定义，图即源码（不再靠 AST 反推流程结构），执行层统一经 [agentproc](https://github.com/jeffkit/agentproc) 起 Agent CLI。
> - 本仓与 npm 包**保留**仅供存量回退参考，不再接受新功能。

轻量 workflow 编排框架：**断点续跑 · HITL · 多 CLI/agent 调度 · 自改安全沙箱 · 质量门**，以及其上的 **L3 codegen 编排层**（把多步编排需求 → 动态生成 flow → 隔离执行）。

纯 ESM · Node ≥ 20（核心编排依赖 agentproc SDK；dashboard/L3 codegen 另携带 react/react-dom/react-router-dom、@xyflow/react、@dagrejs/dagre、elkjs、acorn/acorn-walk 等运行时依赖，以 package.json 为准）

[![npm](https://img.shields.io/npm/v/flowcast)](https://www.npmjs.com/package/flowcast)
[![license](https://img.shields.io/npm/l/flowcast)](LICENSE)

**[完整文档](https://jeffkit.github.io/flowcast/)**

---

## 快速上手

### 1. 安装

```bash
npm install -g flowcast
```

### 2. 前置配置（必须，一条命令）

`orchestrate` 需要有可用的 AI agent CLI（如 `claude`/`cursor`）和 provider 配置。
**新用户直接跑 `init` 自动扫描本机已装的 CLI 并交互式生成配置**：

```bash
flowcast init
```

`init` 会：
- 扫描 PATH 中的 agent CLI（claude/cursor/gemini/codex/aider/...）及其登录凭证
- 让你选要生成 profile 的 CLI、选默认 agent
- 对 BYO-LLM CLI（claude/aider）补问 provider（API key 用 `${ENV}` 形式，明文不入仓）
- 写入 `~/.flowcast/agents.json` + `~/.flowcast/providers.json`（已有则 `.bak` 备份）

想跳过交互（CI/脚本）用 `flowcast init --yes`；想自检环境健康用 `flowcast doctor`。

<details>
<summary>手动配置（不想用 init）</summary>

```json5
// ~/.flowcast/providers.json（机器级，gitignore）
{
  "providers": {
    "anthropic": {
      "type": "anthropic",
      "apiKey": "${ANTHROPIC_API_KEY}"   // 密钥从 env 展开，明文不入仓
    }
  }
}
```

```json5
// ~/.flowcast/agents.json
{
  "agents": {
    "claude-sonnet": {
      "executor": "claude",
      "provider": "anthropic",
      "model": "claude-sonnet-4-6"
    }
  }
}
```

> 详见 `examples/providers.example.json` 和 `examples/agents.example.json`。
</details>

### 3. 跑起来

`orchestrate` 把一段**编排需求**交给 agent，生成一段多步骤的 flow 代码再执行——适合多步骤、可中断续跑的任务（如"审计并修复 lint 后跑测试"、"逐条实现 TODO 清单"）。一句话能搞定的单步任务直接用 `claude`/`cursor` 即可，不必 orchestrate。

> **前置**：`orchestrate` 生成的 flow 会 `import flowcast`，目标仓必须能解析到它。全局装 CLI 后，还需在目标仓里 `npm install flowcast`，否则预检会 fail-fast。

```bash
# 在目标仓装包（orchestrate 生成的 flow 会 import flowcast）
cd <你的目标仓> && npm install flowcast

# 编排需求 → 生成 flow → 校验 → 执行（多步骤任务才值得用）
flowcast orchestrate "把 README 里的 TODO 清单逐条实现" --repo . --agent claude-sonnet

# 干跑验证结构（不烧 API，无需配置）
FLOWCAST_DRY_RUN=1 flowcast orchestrate "审计 src/ 的 lint 问题并修复" --repo .
```

---

## 核心能力

| 能力 | 说明 |
|------|------|
| **断点续跑** | `Checkpoint` 把 flow 拆成可持久化的步骤，中断后传同一 `run-id` 续跑，已完成步骤零重复执行 |
| **HITL** | 可插拔 HITL 后端（terminal / 企业微信），在关键节点阻塞等待人工决策 |
| **多 CLI/agent 调度** | `claude / cursor / gemini / codex / aider / recursive` 各有 adapter，统一 `runAgent` 驱动，可路由、可并行、可互换 |
| **自改安全沙箱** | `withSelfModGuard` 隔离自改，质量门失败硬回滚，让 agent 安全地改自己的代码 |
| **质量门** | `runGate / runGates` 把测试、lint、构建纳入 flow，失败可 rollback / resume-fix / autofix |
| **goal-driven 循环** | `loop` 原语：每轮 fresh context 迭代 + 可选跨-run 记忆 + 质量门验证 + budget 封顶 |
| **L3 codegen 编排** | `orchestrate`：需求 → 受约束生成 flow → 三道护栏校验 → 子进程隔离执行（续跑锁定） |
| **并发子 flow** | `fanOut` 限并发 + worktree 隔离；`runFlow` 把任意 flow 当隔离子进程跑 |
| **可观测看板** | `flowcast dashboard` 扫描运行状态，生成只读单文件 HTML 看板 |

---

## 三层架构

```
L3 编排层 (orchestrator/)         接单 → 动态生成 flow → 校验 → 执行（续跑锁定）
L2 引擎   (核心原语)              Checkpoint / 自改沙箱 / 质量门 / HITL / loop / dry-run
L1 执行器 (agent.js + executor.js) 怎么驱动一个 CLI/agent + provider 能力分层 + 路由
```

---

## 安装

### 全局 CLI（推荐）

```bash
npm install -g flowcast
```

全局安装后，`flowcast`（或 `flowc` / `fc` / `flowx`）命令在任何目录可用，业务项目无需自己的 `node_modules`。

### 项目内安装

```bash
npm install flowcast
```

L3 `orchestrate` 会生成 `import flowcast` 的 flow 代码，目标仓需能解析本包（跑前预检，缺依赖 fail-fast 并给出安装指引）。

---

## 写一个 flow

```js
// .flowcast/flows/my-flow.js
import { parseArgs } from 'util'
import { Checkpoint, runAgent } from 'flowcast'

const { values: opts } = parseArgs({
  options: {
    'run-id': { type: 'string' },
    repo: { type: 'string', default: process.cwd() },
  },
})

const cp = new Checkpoint(opts['run-id'] ?? `run-${Date.now()}`, `${opts.repo}/.flowcast/runs`)

await cp.step('p1.generate', () => runAgent('实现 XXX 功能', { cli: 'claude', cwd: opts.repo }))
await cp.step('p2.review',   () => runAgent('review 上一步的改动', { cli: 'claude', cwd: opts.repo }))

cp.done({ summary: 'done' })
```

```bash
# 首次跑
flowcast run .flowcast/flows/my-flow.js --repo .

# 中断后续跑（传同一 run-id）
flowcast run .flowcast/flows/my-flow.js --run-id run-1234567890 --repo .
```

---

## 配置

在项目根创建 `.flowcast/config.json`（committed）：

```json
{
  "qualityGates": [
    { "name": "test",  "cmd": "npm test",     "onFail": "resume-fix" },
    { "name": "lint",  "cmd": "npm run lint",  "onFail": "autofix", "autofixCmd": "npm run lint:fix" }
  ],
  "agents": {
    "default":  { "cli": "claude", "model": "claude-sonnet-4-6" }
  }
}
```

机器级密钥放 `~/.flowcast/providers.json`（gitignore），用 `${ENV_VAR}` 插值，明文永不入仓。

---

## CLI 命令

```bash
flowcast init                                    # 交互式扫描 + 生成 ~/.flowcast 配置（新用户第一步）
flowcast doctor [--repo .]                       # 自检环境健康（Node/git/CLI/配置），只读
flowcast orchestrate "<需求>" --repo .           # L3：需求 → 生成 flow → 执行
flowcast orchestrate "<需求>" --split --repo .   # 大目标拆子任务 → 并发执行
flowcast run <flow-file> [--run-id <id>]         # 跑 flow（续跑传同一 id）
flowcast run <flow-file> --supervise [--agent a] # 跑 flow，挂了自动修 flow 续跑直到跑通
flowcast flows install <path-to-flow.js>         # 安装自定义 flow 到 ~/.flowcast/flows/
flowcast flows list                              # 列出已安装的用户级 flow
flowcast dashboard --repo . [--open]             # 生成可观测看板 HTML
```

---

## 环境要求

- Node.js ≥ 20
- Git（worktree / 自改沙箱依赖）

---

## 许可证

MIT
