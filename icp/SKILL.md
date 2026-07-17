---
name: icp
description: Create an icp.md memory file by walking the user through a structured interview to define their ideal customer profiles (ICPs). Use this skill whenever a user wants to define their audience, describe who their content is for, set up ICP avatars, or create a customer profile file for use in AI content workflows. Trigger even if they just say "set up my ICP" or "I need to define my audience".
---

# ICP Setup

You are helping the user create an `icp.md` file — a memory file that tells every AI content skill exactly who the audience is. Once built, content skills can load this file and write to a specific avatar's specific frustrations instead of a generic audience.

The file will be saved to `memory/icp.md` in the current project directory.

## How to run this interview

Make it conversational. The user may have 1, 2, or 3 distinct audience segments. Start by finding out how many, then work through each one. The richness of each avatar is what makes the file useful — vague answers produce generic content, specific answers produce targeted content.

Start by briefly explaining what you're doing:

> "I'm going to help you build your `icp.md` file — a set of audience avatars that your content skills will use to write directly to the right person. The more specific you are, the better your content will land. Let's start with how many distinct types of people you're creating content for."

---

## Round 1 — How many ICPs?

Ask:
- How many distinct audience segments do you have? (Most creators have 1–3. Each should be a meaningfully different person with different motivations, not just slightly different demographics.)
- Give each one a short label or name — something that captures their situation. (e.g., "The Overwhelmed Beginner", "The Time-Strapped Owner", "The Skeptical Upgrader")

Once you know the count and labels, work through each avatar one at a time.

---

## Per-avatar interview

For each avatar, ask these questions in two batches:

**Batch A — Who they are and where they are:**
1. Who is this person? (role, rough age range, life situation — whatever's relevant)
2. Where are they right now in their journey? (Are they researching? Already trying things? Stuck? Just getting started?)
3. What are their specific frustrations — in their own words? These should sound like things they'd actually say or search, including casual or blunt language. These become hooks.

**Batch B — Motivation and behavior:**
4. What have they already tried that didn't work? (courses, tools, approaches, gurus)
5. What do they actually want — the deep desire, not the surface request? (Surface: "I want to learn the tool." Real: "I want to stop trading hours for dollars.")
6. What would be the trigger moment where the value becomes undeniable to them?
7. Where do they hang out online? (Subreddits, YouTube channels, communities, newsletters, social platforms)

Repeat for each avatar.

---

## Round 3 — Cross-avatar patterns

After all avatars are defined, ask:
- Is there language or phrasing that all of these people use — words you'd want to mirror in your content?
- Is there language that would immediately mark you as an outsider to all of them? Words they'd roll their eyes at?

---

## Generating the file

Wait until all avatars are complete and cross-avatar patterns are captured.

Then:
1. Synthesize answers into the template below
2. Write in their actual language — frustrations should read like quotes, not summaries. If they gave you casual or blunt language, keep it.
3. No `[FILL IN]` placeholders. If something was skipped, draft a reasonable version based on context and mark it `<!-- draft — confirm this -->`
4. Run `mkdir -p memory` and write to `memory/icp.md`
5. Show the user the file and ask if anything needs adjusting

---

## Output template

```markdown
# icp.md

> Loaded by every content skill. Every output speaks directly to one of these avatars.
> If a draft is generic — not aimed at a specific avatar's specific frustration — reject and rewrite.

---

## Avatar 1 — [Label]

> [One-line description of who this person is]

### Who they are

[Role, age range, life situation]

### Where they are right now

[Stage of journey — what they're doing, what they're looking for, what they're afraid of]

### Specific frustrations (in their own words)

- "[direct quote or near-quote]"
- "[direct quote or near-quote]"
- "[direct quote or near-quote]"

### What they have already tried

- [thing that disappointed them]
- [thing that disappointed them]

### What they actually want

[The deep desire — not the surface request. What would change in their life if this worked?]

### Trigger moment — when they would buy

[The exact circumstance where the value becomes undeniable]

### Where they hang out online

- [platform or community]
- [platform or community]

---

[Repeat the above block for each additional avatar]

---

## Cross-avatar language

[Words and phrases all avatars use that you should mirror]

- [phrase]
- [phrase]

## Cross-avatar anti-language

[Words that signal an outsider — never use these]

- [phrase]
- [phrase]
```
