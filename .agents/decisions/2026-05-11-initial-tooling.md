# Initial Tooling

## Context

This repository is a reusable TypeScript boilerplate for Node.js projects.

## Decision

Use pnpm for package management, TypeScript with native Node ESM settings, Vitest for tests, ESLint for linting, and Prettier for formatting.

## Rationale

These tools cover the minimum development loop for a TypeScript project: install dependencies, type check, test, lint, format, and build. Node ESM settings keep the boilerplate aligned with modern Node.js usage.

## Consequences

The project should keep `package.json` scripts, `tsconfig.json`, ESLint, Prettier, and Vitest configuration in sync when setup behavior changes.
