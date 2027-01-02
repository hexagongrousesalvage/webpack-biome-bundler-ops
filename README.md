# Webpack Biome Bundler Ops

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-hexagongrousesalvage%2Fwebpack-biome-bundler-ops-0A66C2?logo=github)](https://skills.sh/hexagongrousesalvage/webpack-biome-bundler-ops)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/hexagongrousesalvage/webpack-biome-bundler-ops)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/hexagongrousesalvage/webpack-biome-bundler-ops)

Production-ready AI coding agent skills for **Webpack Biome Bundler Ops** (`webpack`, `biome`, `javascript`, `typescript`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install

Install any individual skill with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add hexagongrousesalvage/webpack-biome-bundler-ops@webpack
```

Or install the complete repository pack:

```bash
npx skills add hexagongrousesalvage/webpack-biome-bundler-ops
npx skills add hexagongrousesalvage/webpack-biome-bundler-ops --skill webpack --skill biome
```

## Included Skills (4)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`webpack`](./skills/webpack/SKILL.md)** | Web Runtime & Build Tools | [`check-webpack.mjs`](./skills/webpack/scripts/check-webpack.mjs) | `npx skills add hexagongrousesalvage/webpack-biome-bundler-ops@webpack` | Production Webpack 5 bundling architecture featuring deterministic module IDs, single runtime chunks, persistent fi... |
| 2 | **[`biome`](./skills/biome/SKILL.md)** | Web Runtime & Build Tools | [`check-biome.mjs`](./skills/biome/scripts/check-biome.mjs) | `npx skills add hexagongrousesalvage/webpack-biome-bundler-ops@biome` | Production Biome configuration unifying ultra-fast Rust linting, deterministic formatting, import sorting, accessib... |
| 3 | **[`javascript`](./skills/javascript/SKILL.md)** | Core Web Languages | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx skills add hexagongrousesalvage/webpack-biome-bundler-ops@javascript` | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeout... |
| 4 | **[`typescript`](./skills/typescript/SKILL.md)** | Core Web Languages | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx skills add hexagongrousesalvage/webpack-biome-bundler-ops@typescript` | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalProp... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/webpack/scripts/check-webpack.mjs --json
node skills/webpack/scripts/check-webpack.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
