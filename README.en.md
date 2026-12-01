<div align="center">
  <h1>Claude Code Source Restoration</h1>
  <p>A runnable TypeScript source tree reconstructed from the <code>@anthropic-ai/claude-code</code> npm package's source maps — not an official release.</p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-ESM-3178C6?logo=typescript&logoColor=white"> <img alt="Bun" src="https://img.shields.io/badge/Bun-1.3.5%2B-000000?logo=bun&logoColor=white"> <img alt="Node" src="https://img.shields.io/badge/Node.js-24%2B-339933?logo=nodedotjs&logoColor=white"> <img alt="Official" src="https://img.shields.io/badge/Unofficial-source%20restoration-red">
  <br>
  <img src="preview.png?raw=true" alt="Claude Code CLI" width="700">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Hidden Features Found in the Source](#hidden-features-found-in-the-source)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Introduction

This repository is a complete TypeScript source tree extracted from the `sourcesContent` field of the `cli.js.map` source map shipped in the `@anthropic-ai/claude-code` npm release. It can be built and run locally.

Upstream only publishes a bundled `cli.js`, which cannot be read or debugged directly. After restoration you can read 1,987 TS/TSX source files, set breakpoints, verify behavior, and inspect the compile-time feature switches (`feature()`) that are stripped from the public release.

Typical uses: reading the source, analyzing the architecture of a large Ink/React terminal application, and verifying the actual effect of the three-layer feature gating (compile switch / user type / GrowthBook).

> [!WARNING]
> **This is not an official release**, nor a mirror of an official Anthropic repository.
> - In `package.json`, `"version": "999.0.0-restored"` and `"private": true`; `description` explicitly marks it as a restoration artifact.
> - The "Restoration Notes" section in `AGENTS.md` states this is a rebuilt source tree, not pristine upstream, and that some modules carry fallbacks or shims.
> - `shims/` contains hand-written compatibility layers for native modules (`color-diff-napi`, `modifiers-napi`, `url-handler-napi`, `@ant/computer-use-*`). These are **not** upstream implementations.
> - Source copyright belongs to [Anthropic](https://www.anthropic.com). For technical research and study only.

## Features

| Feature | Description |
|---|---|
| Complete source tree | 1,987 TS/TSX files under `src/` |
| Directly runnable | `bun run dev` boots the CLI |
| Native module shims | `shims/` provides pure-TS substitutes for N-API modules |
| Readable feature switches | Real usage sites of 50 `feature()` compile switches |
| Terminal UI source | 115 component files + 31 subdirectories under `src/components/` (React + Ink) |
| Tool implementations | 53 tool directories (Bash / file editing / Agent / MCP, etc.) |
| Command implementations | 87 slash-command directories |
| No official test suite | No `test/` at the root, and no `lint` / `test` scripts |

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
> The diagram above is a conceptual sketch of module relationships (experimental), not a precise dependency graph of the build output.

## Requirements

- **Bun** ≥ 1.3.5 (`engines.bun` and `packageManager: bun@1.3.5`)
- **Node.js** ≥ 24.0.0 (`engines.node`)
- Native modules: `vendor/` holds native binding sources; `image-processor.node` is a placeholder file

## Installation

```bash
bun install
```

> [!NOTE]
> `bun install` also installs the `file:` local packages under `shims/`. If a restricted network breaks remote dependency resolution, the CLI may fail to boot — the repository provides no offline install path.

## Quick Start

```bash
bun install       # Install dependencies (Bun >= 1.3.5, Node.js >= 24)
bun run dev       # Boot the CLI
bun run version   # Verify version output
```

The scripts defined in `package.json`:

```json
{
  "scripts": {
    "dev": "bun run ./src/dev-entry.ts",
    "start": "bun run ./src/dev-entry.ts",
    "version": "bun run ./src/dev-entry.ts --version"
  }
}
```

## Usage

The entry point is `src/dev-entry.ts`. Before booting it injects a `MACRO` configuration object into `globalThis` (`VERSION`, `BUILD_TIME`, `PACKAGE_URL`, `VERSION_CHANGELOG`, etc.). The original build replaced these macros at bundle time; the restored tree supplies defaults at runtime instead:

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

`dev-entry.ts` also scans source imports to report missing dependencies (`MissingImport`). This is restoration-specific compatibility logic, not upstream behavior.

Hidden CLI flags (derived from source parsing):

```text
--teleport [session]    Resume a teleported session
--remote [description]  Create a remote session
--proactive             Proactive mode
--assistant             Assistant mode
--brief                 Brief mode
--remote-control        Remote control
--hard-fail             Hard-fail mode
--agent-teams           Multi-agent teams
```

## Hidden Features Found in the Source

Reading the restored source reveals many features not enabled in the public release. They are controlled by three gating layers: compile-time `feature()` switches, `USER_TYPE`, and GrowthBook remote flags.

| # | Feature | Source location | Compile switch | Analysis |
|---|---|---|---|---|
| 1 | BUDDY virtual pet | `src/buddy/` | `BUDDY` | [`docs/01-buddy.md`](docs/01-buddy.md) |
| 2 | KAIROS resident assistant | `src/assistant/`, `src/proactive/`, `src/services/autoDream/` | `KAIROS` | [`docs/02-kairos.md`](docs/02-kairos.md) |
| 3 | ULTRAPLAN cloud planning | `src/commands/ultraplan.tsx`, `src/utils/ultraplan/` | `ULTRAPLAN` | [`docs/03-ultraplan.md`](docs/03-ultraplan.md) |
| 4 | Coordinator multi-agent orchestration | `src/coordinator/` | `COORDINATOR_MODE` | [`docs/04-coordinator.md`](docs/04-coordinator.md) |
| 5 | 26+ hidden commands and secret switches | `src/commands.ts`, `src/commands/` | Multiple | [`docs/05-hidden-commands.md`](docs/05-hidden-commands.md) |
| 6 | Bridge remote terminal control | `src/bridge/` (33 files) | `BRIDGE_MODE`, `DAEMON` | [`docs/06-bridge.md`](docs/06-bridge.md) |
| 7 | 50 compile switches and remote gates | All `feature()` call sites | See doc | [`docs/07-feature-gates.md`](docs/07-feature-gates.md) |

### BUDDY Implementation Highlights

- 18 species; 5 rarity tiers (common 60% / uncommon 25% / rare 10% / epic 4% / legendary 1%); plus an independent 1% shiny chance.
- Deterministic generation: account UUID + fixed salt `'friend-2026-401'` → FNV-1a hash → Mulberry32 PRNG, so one account always gets the same pet.
- 6 eye styles + 8 hats; common rarity has no hat.
- 500 ms frame rate ASCII sprite animation; degrades to emoji faces (e.g. `=·ω·=`) on narrow terminals.
- Commands: `/buddy pet`, `/buddy hatch`, `/buddy card`.

### KAIROS Implementation Highlights

- Activated by `assistant: true` in `.claude/settings.json`; session state persists to disk.
- Daily logs written to `<autoMemPath>/logs/YYYY/MM/YYYY-MM-DD.md`.
- Auto-dream: triggered when more than 24 hours have passed since the last consolidation and 5+ new sessions exist. Four phases: Orient → Gather → Consolidate → Prune.
- Locking: `.consolidate-lock` + PID liveness check prevents concurrent consolidation.
- Commands running over 15 seconds are moved to background automatically; persistent cron tasks set `permanent: true` to bypass the 7-day expiry.

### Bridge Implementation Highlights

- Establishes a bidirectional WebSocket channel between the local CLI and claude.ai.
- `bridgePermissionCallbacks.ts` supports remote permission approval; `bridgeStatusUtil.ts` syncs runtime status.
- The remote side can send messages, approve permissions, and view output.

## Configuration

### Environment Variables

The following variables were read from the source; only common ones are listed:

| Variable | Type | Default | Description |
|---|---|---|---|
| `ANTHROPIC_MODEL` | string | unset | Override the model used |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | int | unset | Maximum output tokens |
| `CLAUDE_CODE_DISABLE_THINKING` | flag | unset | Disable thinking |
| `CLAUDE_CODE_PROACTIVE` | flag | unset | Enable proactive mode |
| `CLAUDE_CODE_COORDINATOR_MODE` | flag | unset | Enable coordinator mode |
| `CLAUDE_CODE_BRIEF` | flag | unset | Brief mode |
| `CLAUDE_CODE_USE_BEDROCK` | flag | unset | Use AWS Bedrock |
| `CLAUDE_CODE_USE_VERTEX` | flag | unset | Use Google Vertex |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | flag | unset | Disable auto memory |
| `CLAUDE_CODE_EXTRA_BODY` | JSON string | unset | Extra fields appended to the API request body |
| `CLAUDE_CODE_SYNTAX_HIGHLIGHT` | string | unset | Syntax highlight theme |
| `CLAUDE_CODE_IDLE_THRESHOLD_MINUTES` | int | `75` | Idle threshold |
| `CLAUDE_INTERNAL_FC_OVERRIDES` | JSON string | unset | GrowthBook overrides (`USER_TYPE=ant` only) |

> [!WARNING]
> Inject your own credentials via environment variables when authentication is needed, e.g. `ANTHROPIC_API_KEY=<YOUR_API_KEY>`. **Never write real keys into repository files.** This README records no usable credentials.

### GrowthBook Remote Flags (Excerpt)

| Flag | Controls |
|---|---|
| `tengu_kairos` | KAIROS assistant mode |
| `tengu_onyx_plover` | Auto-dream thresholds (interval / session count) |
| `tengu_cobalt_frost` | Speech recognition (Nova 3) |
| `tengu_ultraplan_model` | Model used by Ultraplan |
| `tengu_ant_model_override` | Internal user model override |
| `tengu_session_memory` | Session memory |
| `tengu_max_version_config` | Auto-update kill switch |

## Project Structure

```text
.
├── src/                  # Core source (1,987 TS/TSX files)
│   ├── dev-entry.ts      # Dev entry, injects MACRO
│   ├── main.tsx          # Main flow
│   ├── commands.ts       # Slash command registration
│   ├── QueryEngine.ts    # Query engine
│   ├── Tool.ts           # Tool base class
│   ├── tools/            # 53 tool directories
│   ├── commands/         # 87 command directories
│   ├── services/         # API / MCP / analytics / autoDream
│   ├── components/       # 115 component files + 31 subdirectories
│   ├── hooks/            # 83 hook files + 2 subdirectories
│   ├── buddy/            # Pet system
│   ├── assistant/        # KAIROS
│   ├── coordinator/      # Multi-agent coordination
│   ├── bridge/           # Remote bridge
│   ├── proactive/        # Proactive mode
│   ├── vim/              # Vim mode
│   └── voice/            # Voice
├── shims/                # TS compatibility layer for native modules
├── vendor/               # Native binding sources
├── docs/                 # 7 hidden-feature analyses
├── AGENTS.md             # Repo conventions + restoration notes
├── package.json
├── tsconfig.json
└── bun.lock
```

## FAQ

- **`bun run dev` reports missing modules**: `dev-entry.ts` scans and lists unresolved imports. Most cases mean `shims/` were not linked by `bun install`, or some `vendor/` native module cannot be loaded on this machine.
- **Version shows `999.0.0-restored`**: that is the restoration marker in `package.json`, not a defect.
- **No `test` / `lint` scripts**: `package.json` genuinely defines none. `AGENTS.md` states there is no unified test suite; validation is manual smoke testing via `bun run dev` plus `bun run version`.
- **`image-processor.node` is only 13 bytes**: the file is a placeholder; the real native implementation must be built from `vendor/`.
- **Behavior differs from the official build**: the restored tree contains fallbacks/shims, and the `feature()` switches in the source were not trimmed per the official build configuration, so the feature set may differ from the released package.

## Contributing

Follow `AGENTS.md`:

- TypeScript + ESM, `react-jsx`; match the surrounding style (many files omit semicolons and use single quotes).
- `camelCase` for variables/functions, `PascalCase` for React components and manager classes, `kebab-case` for command directories (e.g. `src/commands/install-slack-app/`).
- Where comments warn against reordering imports, keep the original order.
- There is no `test/` directory; validate changes with targeted runtime checks close to the modified module.
- Use short imperative commit subjects, e.g. `Fix MCP config normalization`.

## License

`package.json` declares `"license": "SEE LICENSE IN LICENSE.md"`, but **no `LICENSE.md` file exists at the repository root**.

Source copyright belongs to Anthropic. The original README stated "for technical research and study only, do not use commercially". Confirm the actual authorization scope before use.
