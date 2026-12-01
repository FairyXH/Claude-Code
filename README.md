<div align="center">
  <h1>Claude Code 源码还原</h1>
  <p>从 <code>@anthropic-ai/claude-code</code> npm 包 source map 还原的可运行 TypeScript 源码树（非官方发布版）</p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-ESM-3178C6?logo=typescript&logoColor=white"> <img alt="Bun" src="https://img.shields.io/badge/Bun-1.3.5%2B-000000?logo=bun&logoColor=white"> <img alt="Node" src="https://img.shields.io/badge/Node.js-24%2B-339933?logo=nodedotjs&logoColor=white"> <img alt="Official" src="https://img.shields.io/badge/Unofficial-source%20restoration-red">
  <br>
  <img src="preview.png?raw=true" alt="Claude Code CLI" width="700">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## 目录

- [简介](#简介)
- [特性](#特性)
- [环境要求](#环境要求)
- [安装](#安装)
- [快速开始](#快速开始)
- [使用说明](#使用说明)
- [源码里发现的隐藏功能](#源码里发现的隐藏功能)
- [配置](#配置)
- [项目结构](#项目结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 简介

本仓库是从 `@anthropic-ai/claude-code` npm 发布包的 `cli.js.map` 中提取 `sourcesContent` 还原出的完整 TypeScript 源码树，可在本地运行。

官方只发布打包后的 `cli.js`，无法直接阅读与调试。通过 source map 还原后，可以阅读 1,987 个 TS/TSX 源文件、下断点、验证行为，并看到外部发布版中被裁剪的编译期特性开关（`feature()`）。

适用场景：源码研读、分析大规模 Ink/React 终端应用架构、验证三层功能门控（编译开关 / 用户类型 / GrowthBook）的实际效果。

> [!WARNING]
> **这不是官方发布版**，也不是 Anthropic 官方仓库的镜像。
> - `package.json` 中 `"version": "999.0.0-restored"`、`"private": true`，`description` 明确标注为还原产物。
> - `AGENTS.md` 的 "Restoration Notes" 说明这是重建的源码树，不是原始上游，部分模块带 fallback 或 shim。
> - `shims/` 下是手工补写的原生模块兼容层（`color-diff-napi`、`modifiers-napi`、`url-handler-napi`、`@ant/computer-use-*`），**不是**官方实现。
> - 源码版权归 [Anthropic](https://www.anthropic.com) 所有，仅供技术研究与学习。

## 特性

| 特性 | 说明 |
|---|---|
| 完整源码树 | `src/` 下 1,987 个 TS/TSX 文件 |
| 可直接运行 | `bun run dev` 启动 CLI |
| 原生模块 shim | `shims/` 提供 N-API 模块的纯 TS 替代 |
| 特性开关可读 | 50 个 `feature()` 编译开关的真实使用点可见 |
| 终端 UI 源码 | `src/components/` 下 115 个组件文件 + 31 个子目录（React + Ink） |
| 工具实现可见 | 53 个工具目录（Bash / 文件编辑 / Agent / MCP 等） |
| 命令实现可见 | 87 个斜杠命令目录 |
| 无官方测试套件 | 根目录没有 `test/`，也没有 `lint` / `test` 脚本 |

```mermaid
graph TD
  A[src/dev-entry.ts] --> B[src/main.tsx]
  B --> C[src/commands.ts]
  B --> D[src/query.ts]
  B --> E[src/Tool.ts]
  D --> F[src/services/]
  E --> G[src/tools/]
  B --> H["src/components/ (Ink UI)"]
  B --> I[src/hooks/]
  C --> J[src/commands/]
  B --> K[src/bridge/]
  B --> L[src/coordinator/]
  B --> M[src/buddy/]
```

> [!NOTE]
> 上图为模块关系的概念示意（experimental），不是构建产物的精确依赖图。

## 环境要求

- **Bun** ≥ 1.3.5（`engines.bun` 与 `packageManager: bun@1.3.5`）
- **Node.js** ≥ 24.0.0（`engines.node`）
- 原生模块：`vendor/` 保留原生绑定源码，`image-processor.node` 为占位文件

## 安装

```bash
bun install
```

> [!NOTE]
> `bun install` 会同时安装 `shims/` 下的 `file:` 本地包。若网络受限导致远端依赖失败，CLI 可能无法启动——仓库未提供离线安装方案。

## 快速开始

```bash
bun install       # 安装依赖（Bun ≥ 1.3.5、Node.js ≥ 24）
bun run dev       # 启动 CLI
bun run version   # 验证版本号输出
```

`package.json` 中的脚本定义：

```json
{
  "scripts": {
    "dev": "bun run ./src/dev-entry.ts",
    "start": "bun run ./src/dev-entry.ts",
    "version": "bun run ./src/dev-entry.ts --version"
  }
}
```

## 使用说明

入口是 `src/dev-entry.ts`。它在启动前向 `globalThis` 注入 `MACRO` 配置对象（`VERSION`、`BUILD_TIME`、`PACKAGE_URL`、`VERSION_CHANGELOG` 等）。原始构建流程会在打包时替换这些宏；还原版改由运行时提供默认值：

```ts
const defaultMacro: MacroConfig = {
  VERSION: pkg.version,
  BUILD_TIME: '',
  PACKAGE_URL: pkg.name,
  NATIVE_PACKAGE_URL: pkg.name,
  VERSION_CHANGELOG: '',
  ISSUES_EXPLAINER:
    'file an issue at https://github.com/anthropics/claude-code/issues',
  FEEDBACK_CHANNEL: 'github',
}
```

`dev-entry.ts` 还会扫描源码中的导入，用于报告缺失依赖（`MissingImport`）。这是还原工程特有的兼容逻辑，不属于上游行为。

隐藏 CLI 参数（来自源码解析）：

```text
--teleport [session]    恢复传送会话
--remote [description]  创建远程会话
--proactive             主动模式
--assistant             助手模式
--brief                 简报模式
--remote-control        远程控制
--hard-fail             硬失败模式
--agent-teams           多代理团队
```

## 源码里发现的隐藏功能

阅读还原源码后，发现大量未在外部发布版中启用的功能。它们由三层门控控制：编译期 `feature()` 开关、`USER_TYPE` 用户类型、GrowthBook 远程开关。

| # | 功能 | 源码位置 | 编译开关 | 详细分析 |
|---|---|---|---|---|
| 1 | BUDDY 电子宠物 | `src/buddy/` | `BUDDY` | [`docs/01-buddy.md`](docs/01-buddy.md) |
| 2 | KAIROS 常驻助手 | `src/assistant/`、`src/proactive/`、`src/services/autoDream/` | `KAIROS` | [`docs/02-kairos.md`](docs/02-kairos.md) |
| 3 | ULTRAPLAN 云端规划 | `src/commands/ultraplan.tsx`、`src/utils/ultraplan/` | `ULTRAPLAN` | [`docs/03-ultraplan.md`](docs/03-ultraplan.md) |
| 4 | Coordinator 多 Agent 编排 | `src/coordinator/` | `COORDINATOR_MODE` | [`docs/04-coordinator.md`](docs/04-coordinator.md) |
| 5 | 26+ 隐藏命令与秘密开关 | `src/commands.ts`、`src/commands/` | 多个 | [`docs/05-hidden-commands.md`](docs/05-hidden-commands.md) |
| 6 | Bridge 远程遥控终端 | `src/bridge/`（33 个文件） | `BRIDGE_MODE`、`DAEMON` | [`docs/06-bridge.md`](docs/06-bridge.md) |
| 7 | 50 个编译开关与远程门控 | 全树 `feature()` 调用点 | 见文档 | [`docs/07-feature-gates.md`](docs/07-feature-gates.md) |

### BUDDY 关键实现

- 18 种物种；5 级稀有度（common 60% / uncommon 25% / rare 10% / epic 4% / legendary 1%）；另有独立 1% shiny 概率。
- 确定性生成：账号 UUID + 固定盐 `'friend-2026-401'` 经 FNV-1a 哈希 → Mulberry32 PRNG，同一账号恒定得到同一只宠物。
- 6 种眼睛样式 + 8 种帽子；common 稀有度无帽子。
- 500ms 帧率 ASCII 精灵动画；窄终端退化为表情文字脸（如 `=·ω·=`）。
- 命令：`/buddy pet`、`/buddy hatch`、`/buddy card`。

### KAIROS 关键实现

- `.claude/settings.json` 中 `assistant: true` 激活；会话状态持久化到磁盘。
- 每日日志写入 `<autoMemPath>/logs/YYYY/MM/YYYY-MM-DD.md`。
- 自动做梦（Dream）：距上次整合 > 24 小时且新增 5+ 会话时触发，四阶段 Orient → Gather → Consolidate → Prune。
- 锁机制：`.consolidate-lock` + PID 存活检查，防止多进程同时整合。
- 命令超 15 秒自动转后台；持久 cron 任务用 `permanent: true` 绕过 7 天过期。

### Bridge 关键实现

- 本地 CLI 与 claude.ai 之间建立 WebSocket 双向通道。
- `bridgePermissionCallbacks.ts` 支持远程权限审批；`bridgeStatusUtil.ts` 同步运行状态。
- 远程端可发消息、批准权限、查看输出。

## 配置

### 环境变量

以下变量来自源码读取，仅列常用项：

| 变量 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `ANTHROPIC_MODEL` | string | 未设置 | 覆盖使用的模型 |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | int | 未设置 | 最大输出 token |
| `CLAUDE_CODE_DISABLE_THINKING` | flag | 未设置 | 禁用思考 |
| `CLAUDE_CODE_PROACTIVE` | flag | 未设置 | 启用主动模式 |
| `CLAUDE_CODE_COORDINATOR_MODE` | flag | 未设置 | 启用协调器模式 |
| `CLAUDE_CODE_BRIEF` | flag | 未设置 | 简报模式 |
| `CLAUDE_CODE_USE_BEDROCK` | flag | 未设置 | 走 AWS Bedrock |
| `CLAUDE_CODE_USE_VERTEX` | flag | 未设置 | 走 Google Vertex |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | flag | 未设置 | 禁用自动记忆 |
| `CLAUDE_CODE_EXTRA_BODY` | JSON string | 未设置 | 附加到 API 请求体 |
| `CLAUDE_CODE_SYNTAX_HIGHLIGHT` | string | 未设置 | 语法高亮主题 |
| `CLAUDE_CODE_IDLE_THRESHOLD_MINUTES` | int | `75` | 空闲阈值 |
| `CLAUDE_INTERNAL_FC_OVERRIDES` | JSON string | 未设置 | GrowthBook 覆盖（仅 `USER_TYPE=ant`） |

> [!WARNING]
> 需要认证时请通过环境变量注入你自己的凭据，例如 `ANTHROPIC_API_KEY=<YOUR_API_KEY>`。**不要把真实密钥写入仓库文件。** 本 README 不记录任何可用凭据。

### GrowthBook 远程开关（节选）

| 开关 | 控制内容 |
|---|---|
| `tengu_kairos` | KAIROS 助手模式 |
| `tengu_onyx_plover` | 自动做梦阈值（间隔/会话数） |
| `tengu_cobalt_frost` | 语音识别（Nova 3） |
| `tengu_ultraplan_model` | Ultraplan 使用的模型 |
| `tengu_ant_model_override` | 内部用户模型覆盖 |
| `tengu_session_memory` | 会话记忆 |
| `tengu_max_version_config` | 自动更新 kill switch |

## 项目结构

```text
.
├── src/                  # 核心源码（1,987 个 TS/TSX）
│   ├── dev-entry.ts      # 开发入口，注入 MACRO
│   ├── main.tsx          # 主流程
│   ├── commands.ts       # 斜杠命令注册
│   ├── QueryEngine.ts    # 查询引擎
│   ├── Tool.ts           # 工具基类
│   ├── tools/            # 53 个工具目录
│   ├── commands/         # 87 个命令目录
│   ├── services/         # API / MCP / analytics / autoDream
│   ├── components/       # 115 个组件文件 + 31 个子目录
│   ├── hooks/            # 83 个 Hook 文件 + 2 个子目录
│   ├── buddy/            # 宠物系统
│   ├── assistant/        # KAIROS
│   ├── coordinator/      # 多 Agent 协调
│   ├── bridge/           # 远程桥接
│   ├── proactive/        # 主动模式
│   ├── vim/              # Vim 模式
│   └── voice/            # 语音
├── shims/                # 原生模块的 TS 兼容层
├── vendor/               # 原生绑定源码
├── docs/                 # 7 篇隐藏功能分析
├── AGENTS.md             # 仓库开发约定 + 还原说明
├── package.json
├── tsconfig.json
└── bun.lock
```

## 常见问题

- **`bun run dev` 报缺失模块**：`dev-entry.ts` 会扫描并列出未解析的导入。多数情况是 `shims/` 未随 `bun install` 链接，或某个 `vendor/` 原生模块在本机无法加载。
- **版本号显示 `999.0.0-restored`**：这是 `package.json` 中的还原标记，不是缺陷。
- **没有 `test` / `lint` 脚本**：`package.json` 确实未定义。`AGENTS.md` 说明当前无统一测试套件，验证方式是 `bun run dev` 手动冒烟 + `bun run version`。
- **`image-processor.node` 只有 13 字节**：该文件是占位，真实原生实现需在 `vendor/` 中构建。
- **行为与官方版本不一致**：还原树包含 fallback/shim；且源码中 `feature()` 开关未按官方构建配置裁剪，功能集可能与发布版不同。

## 贡献

遵循 `AGENTS.md`：

- TypeScript + ESM，`react-jsx`；沿用周边风格（多数文件省略分号、使用单引号）。
- 变量/函数 `camelCase`，React 组件与管理类 `PascalCase`，命令目录 `kebab-case`（如 `src/commands/install-slack-app/`）。
- 注释警告不要重排导入时，请保留原顺序。
- 无 `test/` 目录，改动后就近做定向运行验证。
- 提交信息用简短祈使句，例如 `Fix MCP config normalization`。

## 许可证

`package.json` 声明 `"license": "SEE LICENSE IN LICENSE.md"`，但**仓库根目录不存在 `LICENSE.md` 文件**。

源码版权归 Anthropic 所有。原 README 声明「仅用于技术研究与学习，请勿用于商业用途」。实际使用前请自行确认授权范围。
