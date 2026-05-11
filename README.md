# ts-boiler-plate

A minimal TypeScript boilerplate for Node.js ESM projects.

## Requirements

- Node.js 22 or later
- pnpm 10

## Setup

```sh
pnpm install
```

## Scripts

Build the project:

```sh
pnpm build
```

Run TypeScript type checks without emitting files:

```sh
pnpm test:type
```

Run tests:

```sh
pnpm test
```

Run ESLint checks:

```sh
pnpm lint
```

Fix auto-fixable ESLint issues:

```sh
pnpm lint:fix
```

Check Prettier formatting:

```sh
pnpm format
```

Apply Prettier formatting:

```sh
pnpm format:fix
```

## Project Structure

```text
.
|-- .agents/
|   |-- decisions/
|   |   `-- 2026-05-11-initial-tooling.md
|   `-- plans/
|       `-- setup-project.md
|-- __tests__/
|   `-- index.spec.ts
|-- src/
|   `-- index.ts
|-- AGENTS.md
|-- README.md
|-- eslint.config.js
|-- package.json
|-- pnpm-lock.yaml
|-- prettier.config.js
|-- tsconfig.json
`-- vitest.config.ts
```

## Tooling

- TypeScript uses `NodeNext` module resolution with strict type checking.
- Vitest is configured for unit tests.
- ESLint uses the flat config format with TypeScript strict rules.
- Prettier handles code formatting.
