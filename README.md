# Super-Resume

A Claude Code project for building a comprehensive, private career document — your "super-resume" — through structured AI interviews. The finished document becomes the source of truth for an n8n workflow that auto-generates tailored resumes per job description.

## What it is

Instead of maintaining a single resume, you build one exhaustive Markdown document containing:

- A **Global Skills Inventory** — every language, framework, tool, and methodology you've used, with proficiency levels
- **Employer blocks** for every role or client over the past 10+ years — stack, contributions, outcomes, metrics, and 4 ready-to-use resume bullet variants per employer
- A **Keyword Cloud** — a flat comma-separated list for regex matching in n8n

The interview process is conversational. Claude asks one question at a time, you answer naturally, and Claude handles the formatting.

## Who it's for

Senior developers actively job searching who want to stop re-writing resumes from scratch and instead maintain one definitive source they can auto-tailor per job posting.

Prerequisites:
- [Claude Code](https://claude.ai/code) (VS Code extension or CLI)
- A Claude subscription (Pro or above recommended for long sessions)
- Optionally: an [n8n](https://n8n.io) instance for resume auto-tailoring

## Setup

### 1. Clone and initialize

```bash
git clone https://github.com/your-username/super-resume.git
cd super-resume
```

### 2. Fill in your profile

Open `CLAUDE.md` and complete the `## User` section with your name, title, location, and primary stack. Claude reads this at the start of every session.

### 3. Fill in your employers

Open `employers.md` and replace the placeholder rows with your actual list of employers and clients. Approximate date ranges are fine.

### 4. Open in Claude Code

```bash
code .
```

Claude will automatically discover `CLAUDE.md`, the interview skill, and the agent. You're ready to start.

---

## Running a session

See `INTERVIEW-PLAN.md` for the complete session guide and copy-paste prompts. The short version:

| Step | What to do |
|------|------------|
| **Session Zero** | Plan your interview order with Claude |
| **Employer Sessions** | One session per employer — `/super-resume-interviewer` |
| **Global Skills** | After all employers are done |
| **Final Assembly** | Produce the complete `super-resume.md` |

Start any session by typing `/super-resume-interviewer` in Claude Code.

---

## File structure

```
super-resume/
├── CLAUDE.md                          ← Fill in your profile here
├── employers.md                       ← Session tracker
├── super-resume.md                     ← The output (starts empty)
├── session-notes.md                   ← Scratch pad
├── INTERVIEW-PLAN.md                  ← Full guide and session prompts
└── .claude/
    ├── agents/
    │   └── super-resume-agent.md       ← Dedicated interview agent
    └── skills/
        └── super-resume-interviewer/
            ├── SKILL.md
            └── references/
                ├── schema.md          ← Employer block template
                └── global-skills.md  ← Skills inventory interview guide
```

---

## Keeping your personal data private

`super-resume.md` will contain your full career history — keep it private.

**Recommended setup:**
- Keep this repo public (it's just the template)
- Store your completed `super-resume.md` in a **private** GitHub Gist or separate private repo
- Point your n8n workflow at the private raw URL

Alternatively: work on a local branch that you never push.

---

## n8n integration

Once `super-resume.md` is complete, an n8n workflow can:

1. Fetch the raw Markdown via a GitHub or HTTP Request node
2. Use the **Keyword Cloud** section for regex matching against a job description
3. Feed the relevant employer blocks + skills section into an LLM node to generate a tailored resume

The document is intentionally formatted for easy parsing: no HTML, no emoji in employer blocks, and a flat keyword list at the end.
