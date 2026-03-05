---
name: blog-writing
description: This skill should be used when the user asks to "write a blog post", "create a blog post from this session", "turn this into a blog post", "blog about this", invokes the "/blog" command, or wants to capture session work as a cruxcapacity.com blog post. Orchestrates a three-phase workflow (extract, interview, synthesize) to produce a blog draft.
version: 0.1.0
---

# Blog Post Writing Skill

Create blog posts from Claude Code session context for cruxcapacity.com. Three-phase workflow: extract session artifacts, interview the author, synthesize a draft.

Output destination: `~/go/src/github.com/fshot/www-cruxcapacity/src/content/blog/`

## Phase 1: Extract

Dispatch the `session-extractor` agent to mine the current session. Pass the topic hint if one was provided (from `/blog <topic hint>` or the user's request).

Present the extracted context to the user. Ask:
- "Here's what I pulled from the session. Anything to correct, add, or skip?"
- "Do you have screenshots to include? (Paste paths or drag files.)"

Wait for user confirmation before proceeding.

## Phase 2: Interview

Ask these three questions **one at a time**. Wait for each answer before asking the next.

1. **"What's the headline insight?"** The take, not the topic. What should the reader walk away knowing?
2. **"Who's reading this?"** Shapes depth of explanation. Engineers? CTOs? Both?
3. **"What surprised you?"** The unexpected parts make the best posts. Detours, failures, things that worked differently than expected.

## Phase 3: Synthesize

Generate the blog post using the extracted context and interview answers. Write the file to:

```
~/go/src/github.com/fshot/www-cruxcapacity/src/content/blog/YYYY-MM-DD-<slug>.md
```

Where `<slug>` is derived from the title (lowercase, hyphens, no special chars).

### Required Frontmatter

```yaml
---
title: "[from interview, concise]"
excerpt: "[2 sentences, max 155 chars, describes content not brand]"
publishDate: "YYYY-MM-DD"
tags: ["[specific, reusable tags]"]
isFeatured: false
---
```

### Post Structure

```
[Opening: the problem or situation, 2-3 sentences. Hook with the specific.]

[Body: the narrative. What happened, what was tried, what worked.
Include AI tooling details where relevant to the story.
Terminal recreations and code blocks inline.
Show decision points and false starts, not just the happy path.]

[Closing: the takeaway. One paragraph.]

## The Setup

[Reference section: full Claude Code configuration inventory.
CLAUDE.md rules that shaped behavior, skills used, MCP servers,
hooks, agents. Formatted for someone to recreate the environment.]
```

### Writing Rules

Before generating, read `references/voice-rules.md` for the complete voice guide and banned word list. Key rules:

- First person. "I" not "we."
- Short sentences. Split at two commas.
- No emdashes. Ever.
- No banned words (see reference file for full list).
- Concrete over abstract. Name the tool, the error, the file path.
- If it sounds like a press release, rewrite it.
- Enough detail for a technical reader to follow along or recreate.

### Visual Artifacts

- Format terminal interactions as styled code blocks (command + output).
- If user provided screenshot paths, copy images to the blog post directory.
- Reference images with relative markdown image syntax.

## After Writing

Present the draft to the user with:
1. The full rendered post
2. A reminder to preview with `cd ~/go/src/github.com/fshot/www-cruxcapacity && npm run dev`
3. Ask: "Want me to adjust anything before you review in the browser?"

## Additional Resources

### Reference Files
- **`references/voice-rules.md`** - Complete voice guide, banned words, quality checklist
