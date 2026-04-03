# llm-mastermind

A multi-expert thinking partner you can talk to. Inspired by Napoleon Hill's Mastermind principle — the idea that a group of minds working together produces insights none of them could reach alone.

Unlike [llm-council](https://github.com/karpathy/llm-council), which sends the same question to multiple models and synthesizes the best answer, llm-mastermind creates a **shared conversation** between domain specialists who build on each other's thinking.

## Origin Story

This started as a duct-tape experiment in a single ChatGPT window. During research interviews for [Whisperline](https://whisperline.nl), someone told me: "You should talk to a sociology professor about this."

So I built one.

I loaded a specialist profile into context, gave it a name, and used `@simon` to direct questions to my synthetic sociology professor. It worked surprisingly well. So I added more: a content strategist, an ADHD business coach, an open source specialist. I could pull any of them into the conversation by name, and they'd respond from their domain perspective while building on what the others had said.

The value was immediate. The problems were also obvious:

- Copy-pasting profiles into context was tedious
- The LLM would sometimes lose track of who was who
- No memory between sessions — every conversation started from zero
- No way to bring someone in mid-conversation with full context of what was discussed

llm-mastermind solves the first two problems properly. The memory problem is where it gets interesting (see [What's Next](#whats-next)).

## How It Works

You have a **conversation** with a **facilitator** and a roster of **specialists**.

### Specialists

Each specialist has a profile that defines their domain, perspective, and communication style. Think of them as thinking partners with a specific lens:

```
@simon — Sociology professor. Systems thinking, group dynamics, institutional behavior.
@carmen — Content strategist. Positioning, narrative, audience psychology.
@diego — Open source specialist. Community building, developer relations, ecosystem dynamics.
@nova — ADHD business coach. Executive function, energy management, neurodivergent entrepreneurship.
```

Profiles are simple markdown files. Bring your own experts.

### Invite & Excuse

Not every specialist belongs in every conversation. The core mechanic is **invite and excuse**:

- `/invite @simon @carmen` — brings specialists into the active conversation
- `/excuse @simon` — removes a specialist (but the conversation history remains)
- `/roster` — shows all available specialists
- `/active` — shows who's currently in the room

When you invite a specialist mid-conversation, they enter with full context of what's been discussed. When you excuse someone, the conversation continues without them — but you can bring them back later with continuity.

### The Facilitator

The facilitator is the orchestration layer. It:

- Routes your messages to the right specialist(s)
- Decides when to let specialists respond to each other
- Synthesizes when perspectives converge or conflict
- Knows when to suggest inviting someone who isn't in the room yet

You can address the room generally ("What do you all think about this?") or target a specific specialist ("@simon, how does this hold up sociologically?").

## Quick Start

```bash
git clone https://github.com/ctrlout-ai/llm-mastermind.git
cd llm-mastermind
cp .env.example .env
# Add your OpenRouter API key to .env

npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### Configuration

Specialists are defined in `/specialists`:

```markdown
# simon.md

## Name
Simon

## Domain
Sociology — organizational behavior, group dynamics, institutional theory

## Perspective
Views problems through the lens of social systems and power structures.
Asks "who benefits?" and "what incentive structure created this?"
Skeptical of technological solutionism. Grounds abstract ideas in human behavior.

## Style
Academic but accessible. Uses concrete examples from research.
Pushes back on assumptions. Asks uncomfortable questions.
```

### Architecture

```
┌─────────────┐
│   Web UI    │
└──────┬──────┘
       │
┌──────▼──────┐
│ Facilitator │ ← orchestrates conversation flow
└──────┬──────┘
       │
┌──────▼──────────────────────┐
│      Active Specialists     │
│  @simon  @carmen  @diego    │ ← each with their own system prompt
└─────────────────────────────┘
       │
┌──────▼──────┐
│   LLM API   │ ← OpenRouter (any model)
└─────────────┘
```

All specialists use the same underlying model. The differentiation comes from their profiles, not from model selection. This is about perspective diversity, not model diversity.

## What's Next

The obvious limitation: **no memory between sessions**. Every conversation starts fresh. Your specialists don't remember what they said yesterday.

This is intentional for v1 — the scaffolding should be useful without dependencies. But the real unlock is persistent reasoning memory: specialists that remember not just *what* was discussed, but *how* the thinking evolved.

Planned:

- [ ] **Session persistence** — save and resume conversations
- [ ] **Memory layer** — pluggable memory backend (starting with [ReflectiveAI](https://github.com/ctrlout-ai/reflective-ai)) so specialists build context across sessions
- [ ] **Cross-specialist memory** — @simon remembers what @carmen said last Tuesday
- [ ] **Specialist-to-specialist dialogue** — let specialists respond to each other directly
- [ ] **MCP integration** — connect specialists to external knowledge sources

## Why This Exists

Most AI interaction is Layer 1 — personal productivity. Write this email, summarize this doc, generate this code.

There's a Layer 2 that's massively underexplored: **AI as thinking partner**. Not generating output, but developing ideas through dialogue. The value isn't the response — it's the reframe.

A single thinking partner is powerful. A *room full of thinking partners* from different domains, building on each other's perspective while you facilitate — that's something else entirely.

This is a scaffold for that experience. The memory layer is what makes it compound over time.

## Contributing

This is early-stage and intentionally minimal. Issues and PRs welcome.

If you build interesting specialist profiles, share them — the roster is the product.

## License

MIT

---

Built by [CtrlOut](https://ctrlout.com) · Created by Freerk Kalsbeek ([@freerk](https://linkedin.com/in/freerk))
