# TOOLS.md — Toolbelt Reference

Use this file for durable tool and integration context.

## Local Development

- Preferred stack: Next.js, React, TypeScript, Convex, Clerk, Tailwind
- Primary repo root: `/Users/ramunasnognys/opencla-codex`

## OpenClaw Runtime

- Main config target path: `~/.openclaw/config.yaml`
- Workspace target paths:
  - `~/.openclaw/workspace-kalvis`
  - `~/.openclaw/workspace-dev`

## Command Conventions

- Read/search: prefer `rg`
- Validate changes: run smallest relevant checks first
- Git safety:
  - Do not push to `main` without passing tests
  - Confirm before deploy or external actions

## Secrets Handling

- Never store real API keys or tokens in this repo.
- Keep secret values in environment variables or secret manager.
- If needed, store only key names and where they are configured.

## Integration Slots (Fill In)

- Discord dev channel ID: `<SET_ME>`
- Calendar IDs: `<SET_ME>`
- External API docs links: `<SET_ME>`
