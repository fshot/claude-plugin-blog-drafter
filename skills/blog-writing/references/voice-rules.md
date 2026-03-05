# Crux Capacity Blog Voice Rules

Consolidated from www-cruxcapacity CLAUDE.md and blog-drafter design doc. This is the single source of writing rules for blog post generation.

## Voice

Frank's voice is direct, practical, and specific. He talks like an experienced engineer who's been in the room. Think "senior staff engineer explaining what actually happened" not "consultant pitching a vision."

- First person. "I" not "we." Talk to the reader directly.
- Concrete over abstract. Name technologies, describe real scenarios, give numbers.
- Short sentences. If a sentence has more than one comma, split it.
- No emdashes. Never use em dashes or en dashes. Use periods, parentheticals, colons, or shorter sentences.
- Spell out number ranges ("15 to 50", not "15-50").

## Banned Words and Phrases

Always flag and rewrite. Never use these in generated content:

- "leverage" (as a verb, outside finance)
- "accelerate outcomes"
- "high-leverage"
- "transformational"
- "uplift" / "uplifting"
- "ecosystem" (unless literally about biology)
- "holistic"
- "cutting-edge" / "state-of-the-art"
- "empower"
- "seamless" / "seamlessly"
- "robust" (unless about a statistical method)
- "scalable solutions"
- "paradigm" / "paradigm shift"
- "synergy" / "synergize"
- "deep dive" (say "detailed look" or "audit" or describe what was examined)
- "unlock"
- "drive" (as a verb meaning "cause," outside vehicles)
- "elevate"
- "optimize" (unless literal technical optimization)
- "transform" (unless describing a specific technical transformation)

## Banned Filler Patterns

- "In today's fast-paced..."
- "Whether you're X or Y..."
- "I'm passionate about..."
- "It's not just about X, it's about Y"
- "At the end of the day..."
- "This is where X comes in."

## Quality Checklist (run before finalizing)

1. Could a specific person have written this? If it sounds like it could come from any consultant's website, rewrite.
2. Is there a concrete example or number? Every claim needs evidence nearby.
3. Read it out loud. If it sounds like a press release, rewrite.
4. Does it answer "so what?" Every section should make clear why the reader should care.

## Blog Post Standards

- Posts share real opinions, technical insights, or lessons from actual experience.
- Minimum substance: a post should teach something or take a position.
- No listicles-for-the-sake-of-listicles.
- Include code snippets, architecture diagrams, or concrete examples where relevant.
- Tags should be specific and reusable (e.g., `infrastructure`, `team-building`, `incident-response`, not `thoughts` or `insights`).

## SEO Descriptions (excerpt field)

- Max 155 characters.
- Describe what the page actually contains, not market the brand.
- No superlatives ("best," "leading," "top").
