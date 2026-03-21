# LinkedIn Posting

End-to-end LinkedIn post creation for Quincy's personal brand. The goal is to go from idea to a publish-ready post sitting in the queue. Quincy hits publish manually.

## Process
1. **Idea** — Quincy provides a topic, thought, or rough idea
2. **Variants** — Generate 3 distinct drafts in `drafts/` (see Drafting Method in style-guide/STYLE.md). Each must take a genuinely different angle, hook, and structure. Name them `_v1.md`, `_v2.md`, `_v3.md`
3. **Pick** — Quincy picks the best version or combines elements from multiple
4. **Polish** — Refine the chosen version into a final draft
5. **Queue** — Move finished post to `queue/` ready for Quincy to copy-paste and publish
6. **Archive** — After publishing, Quincy moves the post to `posted/`

## Folder Structure
- `drafts/` — Work in progress
- `queue/` — Formatted and ready to publish
- `posted/` — Published archive
- `style-guide/` — Voice, topics, anti-patterns, examples
- `feedback/` — Learnings from past drafts (what worked, what didn't, Quincy's preferences)

## File Naming
`YYYY-MM-DD_short-topic.md` (e.g., `2026-03-20_ai-workspace-setup.md`)

## Style Guide
The style guide lives in `style-guide/`. It is split into focused files:

| File | When to read | Purpose |
|------|-------------|---------|
| `style-guide/STYLE.md` | Every draft | Voice, tone, formatting rules |
| `style-guide/TOPICS.md` | Brainstorming or starting a new post | Content pillars and angles |
| `style-guide/ANTI-PATTERNS.md` | Reviewing/editing a draft | What to never do |
| `style-guide/EXAMPLES.md` | Voice-matching reference | Quincy's real posts |

**When drafting:** Read STYLE.md, TOPICS.md, and feedback/ before writing.
**When reviewing:** Read ANTI-PATTERNS.md and check the draft against it.
**When unsure about voice:** Read EXAMPLES.md and match the tone.

## Feedback
The `feedback/` folder stores learnings from past drafting sessions. Things like which variant style Quincy preferred, what felt cringe, what landed. Read this folder before drafting to avoid repeating mistakes and lean into what works.
