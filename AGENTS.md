# AGENTS.md

## Cursor Cloud specific instructions

### Repository status

This repository is currently in a **documentation-only / concept phase** on the `docs/initial-concept` branch. It contains only a `README.md` describing the planned architecture for an "Automation Social Media Manager" — a multi-agent AI system for social media management via Telegram, built on OpenClaw + Repliz.

There is **no source code, no `package.json`, no tests, and no runnable application yet**.

### Planned tech stack (from README)

- **Runtime:** Node.js >= 20, TypeScript
- **Package manager:** npm
- **Framework:** OpenClaw (multi-agent orchestrator)
- **Database:** PostgreSQL (Supabase)
- **UI:** Telegram Bot API
- **APIs:** Repliz (social media bridge), OpenAI/Anthropic (LLM)

### Development environment

- Node.js v22 is available via nvm and satisfies the `>= 20` requirement from the README.
- Once source code is added with a `package.json`, run `npm install` to install dependencies.
- See the README "Quick Start" section for the planned startup sequence (`npm install`, `npm run migrate`, `npm run dev`).

### When code is added

- Lint: check `package.json` for lint scripts (e.g., `npm run lint`).
- Test: check `package.json` for test scripts (e.g., `npm test`).
- Dev server: `npm run dev` (as described in README Quick Start).
- The project will require several environment variables (Telegram bot token, LLM API keys, Repliz credentials, database URL). See the README "Environment Variables" section for the full list.
