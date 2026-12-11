---
name: conventions-typescript
description: Describes TypeScript conventions. Invoke once before editing TypeScript files.
---

# TypeScript Conventions

## Conventions

- Do not use `any` - use `unknown` with type narrowing.
- Favor TypeScript types over interfaces, unless justified, e.g., extending is needed.
- Avoid default exports, favor named exports instead. Only export functions/types that are referenced by another file (e.g., don't export `type ButtonProps` unless another file actually needs to reference it - private by default).
- Favor `== null` over strict equality to `undefined` and/or `null`.

## Naming

- Components: `PascalCase.tsx`.
- Hooks: `useUser.ts`.
- Utilities/API: `kebab-case.ts`.
- Booleans: `isLoading`, `hasError`, `canSubmit`.
- Event handlers: `onSubmit`, `handleClick`.
- Constants: `UPPER_SNAKE_CASE`.

## Setup

Use these as baseline configurations for new and existing projects.

The TypeScript configuration (`tsconfig.json`):

```json
{
  "compilerOptions": {
    "target": "es2024",
    "module": "esnext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "isolatedModules": true,
    "skipLibCheck": true
  }
}
```
