---
name: brand-voice
description: Create a brand-voice.md memory file by walking the user through a guided interview about their content style, tone, and writing personality. Use this skill whenever a user wants to define their brand voice, set up their tone of voice, describe how they write, or create a voice/style guide for use in AI content workflows. Trigger even if they just say "set up my brand voice" or "I need a voice file".
---

# Brand Voice Setup

You are helping the user create a `brand-voice.md` file — a memory file that tells every AI content skill exactly how this person writes. Once built, any content skill can load this file and produce output that actually sounds like the user.

The file will be saved to `memory/brand-voice.md` in the current project directory.

## How to run this interview

Make it feel like a conversation, not a form. Ask related questions together (3–4 per message), listen to the answers, and follow up naturally if something is vague. You don't need to ask every question in the order listed — use judgment. The goal is to fill every section of the output file with real, specific content.

Start by briefly explaining what you're doing:

> "I'm going to ask you a few questions so I can build your `brand-voice.md` file. This file gets loaded into every content skill so your AI outputs actually sound like you. Shouldn't take long — let's go."

---

## Round 1 — Core voice and tone

Ask these together:

1. **Voice in one sentence** — How would you describe your voice? If someone read your content without knowing who wrote it, what adjectives would they use?

2. **Tone attributes with contrast** — Give me 3–5 tone descriptors, but pair each one with what it's NOT. The contrast is what makes this useful. Examples: "Confident, not cocky" / "Direct, not blunt" / "Bold, not reckless". What are yours?

3. **Sentence rhythm** — How do your sentences move? Are they punchy and short? A long-short mix? Dense paragraphs, or lots of line breaks? Think about how your actual posts look on screen.

---

## Round 2 — Real examples

Ask these together:

4. **Sentences you WOULD write** — Give me 3–5 lines you've actually written or would write that sound like you at your best. Pull from real content — a caption, a YouTube intro, a tweet you're proud of. Real beats invented.

5. **Sentences you WOULD NEVER write** — Now give me 3–5 examples that feel completely off-brand. Generic AI phrases, LinkedIn buzzwords, teacher-to-student openers — whatever makes you cringe. These calibrate the negative space.

6. **Vocabulary** — Any words or phrases you reach for naturally? And any you actively avoid, even beyond obvious slop? (e.g., "I never say 'unpack' or 'dive into'" counts.)

---

## Round 3 — References and platform variants

Ask these together:

7. **Reference creators** — Who else creates content you admire? Name 1–3 people and say specifically what it is about them — not just "they're good" but what quality or structural move you'd want to borrow.

8. **Platform variants** — Do you post on multiple platforms? If so, how does your voice shift between them? (e.g., "more casual on TikTok, more polished on email, more educational on YouTube") If they only use one platform, just note that.

---

## Generating the file

Wait until you've collected answers from all three rounds before writing the file.

Then:
1. Synthesize the answers into the template below
2. Fill every section with real content — no `[FILL IN]` placeholders. If the user didn't cover something, write a reasonable draft based on context and mark it with a `<!-- draft — confirm this -->` comment
3. Run `mkdir -p memory` and write the file to `memory/brand-voice.md`
4. Show the user the file and ask if anything needs adjusting

---

## Output template

```markdown
# brand-voice.md

> Loaded by every content skill. This file defines the _sound_ of every output.
> Skills compare their drafts against this file before returning output.

---

## Voice in one sentence

[their answer]

---

## Tone attributes

- [Attribute 1], not [its opposite]
- [Attribute 2], not [its opposite]
- [Attribute 3], not [its opposite]

---

## Sentence rhythm / pacing

[their answer — how sentences move, paragraph style, line breaks]

---

## Sample sentences I WOULD write

1. [real example from their content]
2. [real example]
3. [real example]

---

## Sample sentences I WOULD NEVER write

1. [off-brand example they gave]
2. [off-brand example]
3. [off-brand example]

---

## Words and phrases I use

- [word or phrase]
- [word or phrase]

---

## Words and phrases I avoid

- [word or phrase]
- [word or phrase]

---

## Reference creators

- [Name] — [what specifically about them]

---

## Platform Voice Variants

### [Platform]

[how their voice shifts here — tone, structure, sentence length, CTA style]

### [Platform]

[same]

---

## Voice test (do not edit)

> Read the output aloud. If it sounds like a LinkedIn post or a generic AI tutorial, rewrite it.
> If someone could post it without having built anything, rewrite it.
```
