# Frontend Asset Bundling, WebpackChunk Split Rules & Biome Fast Linting

Frontend Asset Bundling, WebpackChunk Split Rules & Biome Fast Linting — production Agent Skills (webpack, biome, javascript, typescript) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `hexagongrousesalvage/webpack-biome-bundler-ops`
- **Skills**: 4 domain-native Agent Skills
- **Stacks**: Biome / Unified `biome.json`, Strict Lint Rules, Deterministic Formatting & `biome ci` Gates (1), ECMAScript 2025 / Native ESM, `AbortSignal.any`, Async Generators & Structured Cloning (1), TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions (1), Webpack 5 / Deterministic `contenthash`, Persistent Filesystem Cache, `splitChunks` & Asset Modules (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add hexagongrousesalvage/webpack-biome-bundler-ops
```

List available skills or install specific skills selectively:

```bash
npx skills add hexagongrousesalvage/webpack-biome-bundler-ops --list
npx skills add hexagongrousesalvage/webpack-biome-bundler-ops --skill webpack
npx skills add hexagongrousesalvage/webpack-biome-bundler-ops --skill webpack --skill biome
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`webpack`](./skills/webpack/SKILL.md) | Webpack | Web Runtime & Build Tools | Webpack 5 / Deterministic `contenthash`, Persistent Filesystem Cache, `splitChunks` & Asset Modules | [`check-webpack.mjs`](./skills/webpack/scripts/check-webpack.mjs) | `npx skills add hexagongrousesalvage/webpack-biome-bundler-ops --skill webpack` |
| 2 | [`biome`](./skills/biome/SKILL.md) | Biome | Web Runtime & Build Tools | Biome / Unified `biome.json`, Strict Lint Rules, Deterministic Formatting & `biome ci` Gates | [`check-biome.mjs`](./skills/biome/scripts/check-biome.mjs) | `npx skills add hexagongrousesalvage/webpack-biome-bundler-ops --skill biome` |
| 3 | [`javascript`](./skills/javascript/SKILL.md) | JavaScript | Core Web Languages | ECMAScript 2025 / Native ESM, `AbortSignal.any`, Async Generators & Structured Cloning | [`check-javascript.mjs`](./skills/javascript/scripts/check-javascript.mjs) | `npx skills add hexagongrousesalvage/webpack-biome-bundler-ops --skill javascript` |
| 4 | [`typescript`](./skills/typescript/SKILL.md) | TypeScript | Core Web Languages | TypeScript 5.8 / Strict Compiler Flags, Branded Primitives, `satisfies` & Exhaustive Unions | [`check-typescript.mjs`](./skills/typescript/scripts/check-typescript.mjs) | `npx skills add hexagongrousesalvage/webpack-biome-bundler-ops --skill typescript` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`webpack`](./skills/webpack/SKILL.md) | Production Webpack 5 bundling architecture featuring deterministic module IDs, single runtime chunks, persistent filesystem caching, strict asset size budgets, and native Asset Modules. | [Architecture](./skills/webpack/references/architecture-rules.md) · [Checklist](./skills/webpack/references/verification-checklist.md) |
| [`biome`](./skills/biome/SKILL.md) | Production Biome configuration unifying ultra-fast Rust linting, deterministic formatting, import sorting, accessibility checks, and fail-closed `biome ci` repository quality gates. | [Architecture](./skills/biome/references/architecture-rules.md) · [Checklist](./skills/biome/references/verification-checklist.md) |
| [`javascript`](./skills/javascript/SKILL.md) | Production modern JavaScript (ES2025 ESM) patterns covering bounded async iteration, composed `AbortSignal` timeouts, immutable `structuredClone` boundaries, and causal error chaining. | [Architecture](./skills/javascript/references/architecture-rules.md) · [Checklist](./skills/javascript/references/verification-checklist.md) |
| [`typescript`](./skills/typescript/SKILL.md) | Production TypeScript architecture enforcing strict compiler safety (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`), branded domain IDs, discriminated `Result` types, and exhaustive switches. | [Architecture](./skills/typescript/references/architecture-rules.md) · [Checklist](./skills/typescript/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
webpack-biome-bundler-ops/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── webpack/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-webpack.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/webpack/scripts/check-webpack.mjs
node skills/webpack/scripts/check-webpack.mjs --json --cwd .
node skills/webpack/scripts/check-webpack.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Hexagon Grouse Salvage. See [LICENSE](./LICENSE).
