---
name: positioning
description: Create a positioning.md memory file by walking the user through a structured interview to define their market position, niche, unique angle, and competitive differentiation. Use this skill whenever a user wants to define their positioning, clarify their niche, set up a positioning file, or describe how they differ from competitors for use in AI content workflows. Trigger even if they just say "set up my positioning" or "I need to define my niche".
---

# Positioning Setup

You are helping the user create a `positioning.md` file — a memory file that tells every AI content skill what lane this person owns in the market, what topics are in scope, and how their perspective is distinct. Once built, content skills load this file to pick angles, frame topics, and stay on-niche.

The file will be saved to `memory/positioning.md` in the current project directory.

## How to run this interview

This one is about clarity of thought. The user probably has an intuitive sense of their positioning but may not have articulated it precisely. Your job is to help them find the sharpest version. Ask questions, then push for specificity if the answer is broad.

Start by briefly explaining what you're doing:

> "I'm going to help you build your `positioning.md` file — this defines your lane in the market and gets loaded into every content skill so the AI always knows what topics are on-brand, who your competitors are, and what makes your angle unique. Let's dig in."

---

## Round 1 — Market position and angle

Ask these together:

1. **Who are you in this market?** Describe the specific lane you own — not a broad category. The goal is a one-paragraph answer that would immediately separate you from 90% of people in the same space. (e.g., "I show startup founders how to build internal AI tools, not enterprise SaaS teams.")

2. **What's your unique angle?** What do you cover that no one else does, or how do you cover it differently? This could be your background, your access, your method, your stage, your refusal to do certain things.

3. **What are your 3–5 niche pillars?** The recurring topic areas you own. Every piece of content should connect back to at least one of these.

---

## Round 2 — Scope and competitors

Ask these together:

4. **Topics always in scope** — Even if not trending, what topics are always fair game for you? These are your evergreen lanes.

5. **Topics never in scope** — What do you skip even when it's blowing up? This is important for keeping content on-brand. (e.g., "political news", "personal finance", "crypto speculation")

6. **Competitors** — Name 2–3 others in your space and describe specifically how you differ. Not "I'm better" — but what you do that they don't, or what you refuse to do that they do. The more concrete the contrast, the more useful.

---

## Round 3 — Audience and promise

Ask these together:

7. **Where is your audience in their journey?** When someone finds you, what's their situation? Are they brand new to this topic? Intermediate and stuck? Experienced and looking for an edge?

8. **Core promise** — What does someone get from spending time with your content? One sentence. This is the implicit contract you make with every viewer, listener, or reader.

---

## Generating the file

Wait until all three rounds are complete.

Then:
1. Synthesize answers into the template below
2. Push for specificity in the output — if their "unique angle" answer was vague in the interview, sharpen it based on everything they told you
3. No `[FILL IN]` placeholders. If something was skipped, draft a reasonable version based on context and mark it `<!-- draft — confirm this -->`
4. Run `mkdir -p memory` and write to `memory/positioning.md`
5. Show the user the file and ask if anything needs adjusting

---

## Output template

```markdown
# positioning.md

> Defines how [name or brand] is positioned in the market. Loaded by every content skill.
> Skills use this to pick angles, frame topics, and stay on-niche.

---

## Who I am in this market

[One paragraph. The specific lane they own — not a broad category.]

---

## My unique angle

[What they cover that no one else does, or how they cover it differently — background, access, method, refusal to do X]

---

## Niche pillars

1. **[Pillar]** — [one-line description]
2. **[Pillar]** — [one-line description]
3. **[Pillar]** — [one-line description]
4. **[Pillar]** — [one-line description, if applicable]
5. **[Pillar]** — [one-line description, if applicable]

---

## Topics always in scope

[Even if not trending, these are always fair game]

- [topic]
- [topic]

---

## Topics never in scope

[Skip these even when they're blowing up]

- [topic]
- [topic]

---

## How I differ from competitors

- vs [Name]: [specific contrast — what you do that they don't, or vice versa]
- vs [Name]: [specific contrast]

---

## Audience stage

[Where the viewer is in their journey when they find this content]

---

## The core promise I make (implicitly) with every piece of content

[One sentence — what the viewer/reader/listener gets from spending time here]
```
