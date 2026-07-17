# Foundational Skills

Three Claude Code skills that build the memory files every AI content system should start with: **who you're talking to**, **where you stand in the market**, and **how you actually sound**.

This is a gift — free to use, free to share, no strings attached.

---

## Why these three

Most people trying to get good, on-brand output from AI either skip this step entirely (and get generic slop) or spend hours manually writing brand documents from a blank page. These three skills do neither — they interview *you*, then generate the files for you.

Once built, the resulting markdown files become the memory layer for any AI content workflow: script generators, caption writers, email drafts, carousel copy, whatever you're building. Instead of every generation starting from zero, it starts already knowing your audience, your lane, and your voice.

| Skill | What it builds | What it's for |
|---|---|---|
| `icp` | `memory/icp.md` | Your audience — 1–3 detailed avatars, their real frustrations (in their own words), what they've already tried, what they actually want, and where they hang out |
| `positioning` | `memory/positioning.md` | Your lane in the market — your unique angle, your niche pillars, what's in scope vs. never in scope, and how you differ from competitors |
| `brand-voice` | `memory/brand-voice.md` | How you actually write — tone, rhythm, real examples of what you'd write (and what you'd never write), vocabulary, and how your voice shifts across platforms |

Each one runs as a short, conversational interview — a handful of questions, batched together so it doesn't feel like a form. At the end, you get a complete markdown file, shown to you before anything is finalized.

---

## How to install

Each skill is a self-contained folder with a single `SKILL.md` file — no dependencies, no setup, works in any project.

1. Download or clone this repo
2. Copy the skill folder(s) you want into `.claude/skills/` in your project:

```
your-project/
└── .claude/
    └── skills/
        ├── icp/
        │   └── SKILL.md
        ├── positioning/
        │   └── SKILL.md
        └── brand-voice/
            └── SKILL.md
```

3. That's it. No registration step, no config, no API keys.

## How to use

Just ask, in plain language, inside a Claude Code session in that project:

- "set up my ICP"
- "let's do my positioning"
- "I need to define my brand voice"

Claude will recognize the request, run the interview, and write the file to `memory/` in your project.

**Suggested order:** `positioning` → `icp` → `brand-voice`. Positioning gives you clarity on your lane first, which makes the ICP interview sharper, and by the time you get to brand voice you've already been talking through your business for two rounds — the answers tend to come easier.

---

## What you get at the end

Real files, not templates with blanks left in them. Each skill pushes for specificity — real quotes, real examples, real contrasts — rather than accepting the first generic answer. If you skip something, it drafts a reasonable version and flags it for you to confirm rather than leaving a placeholder.

These files are designed to be loaded into the system prompt of any downstream AI skill you build — so every future generation is grounded in your actual audience, your actual positioning, and your actual voice, instead of generic AI output.

---

## A note on why this matters

The AI content tools everyone's building all fall apart on the same thing: they generate *something*, but it doesn't sound like anyone, isn't aimed at anyone specific, and doesn't say anything a competitor couldn't also say. That's not a prompting problem — it's a missing-context problem. These three files are the fix. Build them once, load them into everything else you build, and the "sounds like AI" problem mostly disappears.

Enjoy — and if you build something useful with these, I'd love to see it.
