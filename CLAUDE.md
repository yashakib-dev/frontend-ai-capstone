# Project Rules

Frontend AI Engineering capstone — build a production-ready React app using AI-assisted development.

## Stack

- React (functional components, hooks)
- TypeScript (strict mode)
- Node.js
- Tailwind CSS

## Project Structure

As the app grows, organize code like this:

- `src/components/` — reusable UI components
- `src/hooks/` — custom React hooks
- `src/pages/` — page-level components
- `src/lib/` — shared helpers and utilities

Colocate types and tests near the code they belong to when it keeps things clear.

## Coding Style

- Use TypeScript for all source files; avoid `any` unless unavoidable
- Prefer functional components over class components
- Use meaningful names for components, props, and variables
- Extract reusable logic into hooks; extract reusable UI into components
- Style with Tailwind utility classes; avoid inline styles unless necessary
- Keep components focused — split files that handle multiple responsibilities

## Git

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` — new feature
- `fix:` — bug fix
- `refactor:` — code change that neither fixes a bug nor adds a feature
- `docs:` — documentation only
- `chore:` — tooling, dependencies, or config

Example: `feat: add task list component`

## AI Instructions

- Match existing patterns before introducing new abstractions
- Keep changes scoped to what was requested; avoid drive-by refactors
- Explain non-obvious code choices briefly before or while generating
- Keep components modular and composable
- Do not add dependencies unless they clearly solve a problem the stack cannot
- Do not commit unless explicitly asked
