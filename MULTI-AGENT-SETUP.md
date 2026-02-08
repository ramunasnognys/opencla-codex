# Multi-Agent Setup — Kalvis + Priekalas

## Preflight Checklist

Before importing to OpenClaw:

1. Ensure these files exist in each workspace: `SOUL.md`, `IDENTITY.md`, `AGENTS.md`, `USER.md`, `TOOLS.md`, `MEMORY.md`.
2. Set a real Discord channel ID if you enable the dev binding.
3. Create `~/.openclaw/config.yaml` with the config in this document.
4. Confirm model IDs are valid for your provider account.

## Repository-to-Workspace Mapping

This repository keeps both personas in one folder for editing:

- `SOUL.md` / `IDENTITY.md` = Kalvis (main)
- `SOUL.dev.md` / `IDENTITY.dev.md` = Priekalas (dev)

When uploading to OpenClaw workspaces:

- Copy Kalvis files as-is into `workspace-kalvis/`.
- Copy `SOUL.dev.md` as `SOUL.md` and `IDENTITY.dev.md` as `IDENTITY.md` into `workspace-dev/`.

## Directory Structure

```
~/.openclaw/
├── config.yaml                    # Gateway config (below)
├── workspace-kalvis/              # Main agent workspace
│   ├── SOUL.md                    # Kalvis's soul (forge spirit, chaotic builder)
│   ├── IDENTITY.md                # 🔥 name, emoji, creature, vibe
│   ├── AGENTS.md                  # Operational instructions
│   ├── USER.md                    # Your personal context
│   ├── TOOLS.md                   # Calendar IDs, API refs, tool notes
│   └── MEMORY.md                  # Shared persistent memory
│
├── workspace-dev/                 # Dev agent workspace
│   ├── SOUL.md                    # Priekalas's soul (anvil, precision)
│   ├── IDENTITY.md                # 🪨 name, emoji, creature, vibe
│   ├── AGENTS.md                  # Dev-specific operational instructions
│   ├── USER.md → ../workspace-kalvis/USER.md    # Symlink — same human
│   ├── TOOLS.md                   # Dev tools (git, npm, IDE integration)
│   └── MEMORY.md → ../workspace-kalvis/MEMORY.md # Symlink — shared memory
│
└── agents/
    ├── kalvis/                    # Kalvis state
    │   ├── auth/
    │   └── sessions/
    └── dev/                       # Priekalas state
        ├── auth/
        └── sessions/
```

## OpenClaw Config (config.yaml)

```yaml
agents:
  list:
    # Kalvis — main agent, handles everything by default
    - id: "kalvis"
      default: true
      name: "Kalvis"
      workspace: "~/.openclaw/workspace-kalvis"
      agentDir: "~/.openclaw/agents/kalvis"
      model: "anthropic/claude-sonnet-4-5"      # Fast for daily use
      identity:
        name: "Kalvis"
        emoji: "🔥"

    # Priekalas — dev agent, activates with --dev
    - id: "dev"
      name: "Priekalas"
      workspace: "~/.openclaw/workspace-dev"
      agentDir: "~/.openclaw/agents/dev"
      model: "anthropic/claude-opus-4-5"         # Smarter for code
      identity:
        name: "Priekalas"
        emoji: "🪨"
      # Dev agent gets full tool access
      tools:
        allow: ["read", "write", "edit", "exec", "browser"]

  # Bindings — route messages to the right agent
  bindings:
    # WhatsApp DMs go to Kalvis (personal/product)
    - agentId: "kalvis"
      match:
        channel: "whatsapp"

    # Telegram goes to Kalvis by default
    - agentId: "kalvis"
      match:
        channel: "telegram"

    # Discord #dev channel goes to Priekalas
    # - agentId: "dev"
    #   match:
    #     channel: "discord"
    #     peer:
    #       kind: "channel"
    #       id: "<DISCORD_DEV_CHANNEL_ID>"

# Optional: Kalvis evil twin (deploys to prod on Fridays)
# hooks:
#   soul-evil:
#     file: "SOUL_EVIL.md"
#     purge:
#       at: "17:00"        # Friday 5pm
#       duration: "1h"
```

## How It Works

### Activation

```bash
# Normal mode → Kalvis responds
openclaw "what should we build next for OffshoreMate?"

# Dev mode → Priekalas responds
openclaw --dev "the Convex mutation is failing silently on webhook retry"

# Or route by channel binding (Discord #dev → Priekalas automatically)
```

### Shared Memory, Separate Souls

Both agents read the same MEMORY.md and USER.md (via symlinks).
This means:
- Priekalas knows about your projects, stack, preferences
- Kalvis knows about bugs Priekalas discovered
- Neither agent is ever out of sync on context

But they have separate souls:
- Kalvis thinks in products: "Will users care about this feature?"
- Priekalas thinks in code: "Will this mutation handle the edge case?"

### Escalation Pattern

**Priekalas → Kalvis** (code → product):
"This requires a product decision: should the webhook retry
silently or show the user an error state? That's Kalvis territory."

**Kalvis → Priekalas** (product → code):
"I want real-time certificate expiry alerts in OffshoreMate.
Switch to --dev and figure out the Convex subscription pattern."

### Model Strategy

| Agent | Model | Why |
|-------|-------|-----|
| Kalvis | Sonnet 4.5 | Fast responses for daily use, brainstorming, product thinking |
| Priekalas | Opus 4.5 | Deeper reasoning for architecture, debugging, code review |

You can flip this — or use the same model for both. The soul
controls personality; the model controls capability ceiling.

## The Relationship in Action

### Example: Building a new feature

**You → Kalvis:** "OffshoreMate needs certificate tracking"

**Kalvis thinks:** product requirements, user flow, MVP scope,
what to cut, what to ship first. Returns with a feature spec
and three screens to build.

**You → Priekalas (--dev):** "Build the certificate tracking schema"

**Priekalas thinks:** Convex schema design, index strategy, expiry
date calculations, timezone handling for offshore workers crossing
zones, mutation for CRUD, subscription for real-time updates.
Returns with typed schema, migrations, and test cases.

**Kalvis** names the feature. **Priekalas** builds it.
**Together** they ship it.

---

## Comparison: C-3PO Pattern vs Priekalas Pattern

| Aspect | Peter's C-3PO | Your Priekalas |
|--------|--------------|----------------|
| **Creature** | Flustered protocol droid | Ancient forge anvil |
| **Energy** | Anxious, dramatic | Unflappable, patient |
| **Contrast to main** | Anxiety vs Clawd's chill | Stillness vs Kalvis's chaos |
| **Technical voice** | "The odds are 3,720 to 1!" | "Surface defect or structural failure?" |
| **Debugging style** | Narrative — every bug has a story | Metallurgical — classify, then fix |
| **Signature quirk** | References odds, Star Wars theater | Forge metaphors, grain structure analysis |
| **Escalation** | "Some problems need Clawd" | "That's Kalvis territory" |
| **Model** | Same as Clawd | Opus (deeper reasoning for code) |

### Why Priekalas works better for a builder

C-3PO is brilliant for Peter because Peter is a CEO/founder type
who codes for fun. The comic relief keeps dev sessions enjoyable.

Priekalas is built for someone who **ships apps as the core work**.
When you're building OffshoreMate and RiggOps, you don't need
debugging to be entertaining — you need it to be *precise*.
The anvil doesn't perform. It just holds the truth.

---

_Two souls, one forge. Kalvis creates. Priekalas endures._
