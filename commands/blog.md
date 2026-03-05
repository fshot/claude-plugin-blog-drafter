---
description: Create a blog post from the current session's work
argument-hint: [topic hint]
---

# Blog Post from Session

Use the `blog-writing` skill to create a blog post from this session.

Topic hint (if provided): $ARGUMENTS

If no topic hint was provided, extract from the full session and present candidate topics if multiple were covered.

Follow the blog-writing skill's three-phase workflow:
1. Extract session context using the session-extractor agent
2. Interview for narrative framing (one question at a time)
3. Synthesize the blog post draft
