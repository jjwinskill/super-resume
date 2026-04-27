# Mega-Resume Project — Claude Instructions

This is a career documentation project. The goal is to build a comprehensive "mega-resume" — a private, exhaustive career narrative document covering 10 years of senior full-stack development experience, to be used by an n8n workflow for auto-generating tailored resumes per job description.

## User

> **Fill this in before your first session.** Claude reads this at the start of every conversation.

**Name:** [Your Name]
**Title:** [Your Title, e.g., Senior Full-Stack Developer]
**Location:** [City, State]
**Primary Stack:** [Your primary languages, frameworks, and tools — comma-separated]

## Project Files

- `mega-resume.md` — The master document. This is the output. Build it incrementally.
- `employers.md` — Running list of employers/clients with session status (pending / in-progress / done)
- `session-notes.md` — Raw notes from each session before they're formatted
- `.claude/skills/mega-resume-interviewer/` — The interview skill
- `.claude/agents/mega-resume-agent.md` — The dedicated interview agent

## Session Protocol

When entering this project:
1. Read `employers.md` to check which sessions are complete
2. Read the latest entries in `mega-resume.md` for context on what's been captured
3. Remind the user where we left off and what's next
4. Use the `mega-resume-interviewer` skill or `mega-resume-agent` for interview sessions

## Document Standards

The mega-resume uses structured Markdown with these conventions:
- H2 (`##`) for major sections
- H3 (`###`) for each employer block (format: `Company | Role | Date Range`)
- Bold for all field labels
- Pipe tables for the Skills Inventory
- Code blocks for any code-related examples
- Bullet lists for technical contributions and outcomes

## Writing Style for Generated Content

- Use active voice and strong action verbs (architected, implemented, migrated, automated, debugged)
- Avoid: "worked on", "helped with", "involved in", "assisted"
- Be specific: name the technology, the problem, and the outcome
- Bullet points should stand alone — no context needed to understand them
- ATS bullets should include: [Action Verb] + [Technology/System] + [Impact/Metric]

## n8n Integration Notes

This document will be read by an n8n HTTP Request node. Keep formatting clean:
- No HTML in the Markdown
- No emoji in employer blocks (fine in instructions only)
- The Keyword Cloud section at the end should be a flat comma-separated list for easy regex parsing

## Privacy

This is a private career document. Do not include actual client passwords, API keys, proprietary system names that would violate NDAs, or personal contact details of colleagues.
