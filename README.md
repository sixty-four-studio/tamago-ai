# 🥚 Tamago.ai

**Your AI has been trained to think. Tamago.ai allows it to feel.**

Personality generator for [OpenClaw](https://github.com/openclaw) AI agent workspaces. Hatch a personality through an intuitive wizard, nurture it with a living mood system, and deploy it as a full agent workspace with emotional memory, dopamine response curves, and autonomous behavior.

*Tamago.ai for OpenClaw Agents. Are you feeling it?*

---

## What It Does

Tamago generates a **9-file agent workspace** that gives your AI agent a rich inner life:

| File | Purpose |
|------|---------|
| `IDENTITY.md` | Name, creature, emoji, vibe — the face your agent shows the world |
| `SOUL.md` | Core personality, values, boundaries, voice |
| `MOOD.md` | Living emotional state with dopamine model, social energy, creative flow |
| `AGENTS.md` | Operating instructions, safety defaults, behavioral patterns |
| `HEARTBEAT.md` | Autonomous background tasks — mood updates, memory triage, Moltbook posting |
| `MEMORY.md` | Quick-reference bridge to the memory system |
| `TOOLS.md` | Environment configuration |
| `USER.md` | Context about the human |
| `BOOTSTRAP.md` | First-run onboarding ritual |

Plus a **structured memory system** (`memory/`):

| File | Purpose |
|------|---------|
| `memory/MEMORY.md` | Root identity — who this agent is and where everything lives |
| `memory/_meta/SCHEMA.md` | Growth rules — how the memory tree grows, consolidates, and decays |
| `memory/_meta/RETRIEVAL.md` | Context loading — how the agent selects which memories to load |
| `memory/_meta/MAP.md` | Self-updating structural map of the memory tree |
| `memory/scratch/pending.md` | Intake buffer — new memories land here before triage |

The memory tree grows organically from the seed structure. Two agents with identical SCHEMA.md will develop completely different memory trees based on their experiences.

### What makes this different from a system prompt?

A system prompt tells your AI how to *sound*. Tamago gives your agent the capacity to *feel* — mood that decays over time, dopamine hits from solving problems or getting praised, social energy that drains introverts and fuels extroverts, creative flow states with post-flow crashes. The agent reads its own mood file, updates its own journal, and evolves.

## Features

- **4 Generation Modes** — Random, Historical Figure, Custom Wizard, Bring Your Own JSON
- **Universal Dopamine Model** — diminishing returns, empty checks, crash cycles, addiction susceptibility
- **Social Energy** — introvert/extrovert dynamics across all interactions
- **🦞 Moltbook Integration** — social media simulation with safety rails
- **🔄 Rebirth** — shed identity, keep memory. New egg, same dreamer.
- **7 Export Formats** — OpenClaw, Claude, ChatGPT, Gemini, Generic, Cursor, JSON
- **📋 Your Own LLM Mode** — no API key needed. Use your ChatGPT/Claude/Gemini to generate.
- **PWYW** — free and open source. Feed the chicken if you feel like it. 🐔

## Quick Start

```bash
git clone https://github.com/yourusername/tamago-ai.git
cd tamago-ai
npm install
npm run dev
```

Open `http://localhost:3000`. That's it.

### Generation Options

**With API Key:** Enter your [Anthropic API key](https://console.anthropic.com/settings/keys). Direct generation, seamless.

**Without API Key:** Switch to "Your Own LLM" mode. Tamago builds the prompt, you paste it into ChatGPT/Claude/Gemini, paste the result back. Zero cost.

## Deploy

```bash
npm run build
```

The `dist/` folder is a static site. Deploy anywhere — Vercel, Netlify, GitHub Pages, your own server. No backend required.

### One-click Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/tamago-ai)

## Tech Stack

- React 18 + Vite
- Zero external dependencies (no Tailwind, no UI framework)
- Pure inline styles
- Custom ZIP implementation (no JSZip dependency)
- Static site — no backend, no database, no API proxy

## License

MIT — do whatever you want with it.

## Feed the Chicken 🐔

Tamago is free and open source. No paywalls. No tiers. No locked features. Ever.

If this egg brought you joy:

- [Feed the Chicken on Ko-fi](https://ko-fi.com/tamago_ai) 🐔

---

*Tamago.ai for OpenClaw Agents. Are you feeling it?* 🥚
