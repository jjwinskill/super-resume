# Super-Resume Interview Plan

**[Your Name] — [Your Title]**
_Last Updated: [Month Year]_

---

## Overview

This document is the complete reference for the super-resume interview project. It covers:

- The goal and intended use of the super-resume
- The full file/folder structure to set up in VSCode/Claude Code
- How to run each type of session
- The prompts for each session type, ready to copy-paste
- What to do after all sessions are complete

---

## Goal

Build a single, comprehensive `super-resume.md` document containing:

1. A **Global Skills Inventory** (tables of languages, frameworks, auth, APIs, DevOps, tools)
2. **Employer blocks** for every client/company, each containing:
   - Context, stack, technical contributions, outcomes, metrics
   - 4 resume bullet variants per employer (ATS, Impact, Technical, Leadership)
3. A **Keyword Cloud** — a flat comma-separated list of every technology and methodology mentioned, for n8n regex matching

This document becomes the source of truth for an n8n workflow that auto-generates tailored resumes per job description.

---

## Project Setup (One-Time)

### 1. Create the project directory

```bash
mkdir ~/super-resume
cd ~/super-resume
git init
```

### 2. Copy skill files into place

Place the files from this package at:

```
~/super-resume/
├── CLAUDE.md                          ← Project instructions for Claude
├── employers.md                       ← Session tracker (fill in your employers)
├── super-resume.md                     ← The output (starts empty)
├── session-notes.md                   ← Raw notes scratch pad
├── INTERVIEW-PLAN.md                  ← This document
└── .claude/
    ├── agents/
    │   └── super-resume-agent.md       ← Dedicated interview agent
    └── skills/
        └── super-resume-interviewer/
            ├── SKILL.md               ← Main skill
            └── references/
                ├── schema.md          ← Employer block output template
                └── global-skills.md  ← Global inventory interview guide
```

### 3. Fill in employers.md

Open `employers.md` and replace the placeholder rows with your actual list of employers/clients. Include approximate date ranges. Don't worry about exact dates — close is fine.

### 4. Open in Claude Code (VSCode)

```bash
code ~/super-resume
```

Claude will automatically discover `CLAUDE.md` and the skill/agent files. The `super-resume-interviewer` skill and `super-resume-agent` will be available in your next session.

---

## Session Types

There are 5 types of sessions:

| Session Type                | When                     | Prompt File                       |
| --------------------------- | ------------------------ | --------------------------------- |
| **Session Zero**            | Before anything else     | `assets/session-zero.md`          |
| **Employer Session**        | One per employer/client  | `assets/session-starter.md`       |
| **Global Skills Inventory** | After all employers done | `assets/global-skills-prompt.md`  |
| **Final Assembly**          | Very last step           | `assets/final-assembly-prompt.md` |
| **Add-On Session**          | Anytime — fill in gaps   | See below                         |

---

## Session Zero — Planning

**When:** Before your first employer interview.
**Goal:** Organize your employer list into the best interview order. Figure out how many sessions you'll need.

**Prompt:**

```
/super-resume-interviewer

Before we begin the actual interviews, I want to do a planning session. I have a list of client companies and employers I've worked with. Help me organize them into the best interview order, and estimate how many sessions we'll need.

Here is my client/employer list:
[PASTE YOUR LIST HERE]

For each one, ask me:
1. Roughly how long was the engagement?
2. Was this technically complex or more maintenance/support work?
3. Is this a company I'd highlight to a hiring manager?

Then suggest an interview order (most impactful first) and a session plan.
```

**After this session:**

- Update `employers.md` with the confirmed order and any date info
- Update the status of Session Zero to ✅

---

## Employer Sessions (One Per Client)

**When:** One session per employer. Can do multiple per day if you have time and energy.
**Goal:** Full interview of one employer → formatted Markdown block appended to `super-resume.md`

**Recommended pace:** 1-2 per day, ~30-45 minutes each

### Starting Prompt

```
/super-resume-interviewer

You are helping me build my super-resume — a comprehensive, private career narrative document covering development work. This document will be used by an n8n workflow to auto-tailor resumes for job descriptions.

My background: [Paste your title and primary stack here — e.g., "Senior Full-Stack Developer specializing in TypeScript, React, Node.js, and AWS. Based in Seattle, WA."]

STATUS:
- Employers completed so far: [LIST COMPLETED EMPLOYERS, OR "None — starting fresh"]
- Employer to cover today: [EMPLOYER NAME]
- Files I'm attaching as context: [LIST ANY FILES, e.g. "old LinkedIn export", "GitHub README from that project"]

Start by acknowledging where we are in the project. Then begin the interview for [EMPLOYER NAME].
```

### During the Session

- Answer questions honestly and in detail — the more specific, the better
- If you genuinely can't remember something, say so: Claude will try a different angle
- You don't need to be polished — Claude will clean up the language in the output
- At any point you can say "let's skip this" or "add that to the notes for later"

### After the Session

Claude will produce the employer block. Review it, then:

1. Copy the block into `super-resume.md` (or ask Claude to write it there directly)
2. Update `employers.md`: change status to ✅
3. Add a line to the Session Log in `employers.md`

---

## Global Skills Inventory Session

**When:** After ALL employer sessions are complete.
**Goal:** Build the top-level skills tables used for n8n keyword matching.

**Prompt:**

```
/super-resume-interviewer

All employer sessions are complete. Now let's run the Global Skills Inventory session. This will produce the top-level skills section of my super-resume, which the n8n tailoring workflow will use for keyword matching.

I want to cover:
- Languages & Runtimes
- Frameworks & Libraries
- Auth & Security
- APIs & Integrations
- DevOps & Infrastructure
- n8n Workflow Automation
- Tools & Environment
- Open Source & Side Projects

Interview me through each section, one question at a time. At the end, produce the formatted Global Skills Inventory section.
```

**After this session:**

- Paste the Skills Inventory section at the top of `super-resume.md` (above the employer blocks)
- Update session tracker status to ✅

---

## Final Assembly Session

**When:** After the Global Skills session is done.
**Goal:** Produce the complete, assembled `super-resume.md` document.

**Prompt:**

```
/super-resume-interviewer

All interview sessions are complete. Now I need you to assemble the final super-resume document. Use all the employer blocks and the global skills inventory we've built together.

The final document should include:

1. Header (name, location, contact info placeholder, last updated date)
2. Professional Summary (3-5 sentences synthesizing my strongest positioning)
3. Global Skills Inventory (tables and bullet lists from our skills session)
4. Career Narrative (all employer blocks in reverse chronological order)
5. A "Keyword Cloud" section — a flat comma-separated list of every technology, tool, framework, and methodology mentioned anywhere in the document, for n8n regex matching

Format it as clean Markdown. I'll save it as super-resume.md in a private GitHub repo.

After generating it, also give me a brief summary of my strongest positioning angles — what types of roles and companies should this super-resume be targeting?
```

---

## Add-On Sessions (Fill In Gaps)

Use these any time you remember something you missed, want to add more detail, or want to update a block after a new project.

**Prompt template:**

```
/super-resume-interviewer

I want to add to / update the [EMPLOYER NAME] block in my super-resume. Here's what I want to add:
[DESCRIBE WHAT YOU WANT TO ADD]

Interview me about this, then update the block and show me the revised version.
```

---

## Tips for Getting the Most Out of Each Session

1. **Set a timer.** 30-45 minutes per employer is ideal. Quality over speed.
2. **Have artifacts handy.** If you have old Slack messages, GitHub repos, Jira tickets, or even emails from that time period — having them open helps you recall detail.
3. **Don't filter yourself.** Even things that seem small or obvious may be worth capturing. Let Claude decide what's significant.
4. **Probe your own vagueness.** If you catch yourself saying "we built an API" — stop and be more specific: what kind of API, what did it do, who consumed it?
5. **Trust the output.** Claude will reframe your conversational answers into professional language. Review the output but don't over-edit — if it's accurate, it's good.
6. **Update employers.md religiously.** This is your progress tracker. Don't skip it.

---

## Final Document Structure (Target)

```
super-resume.md
├── Header (Name, Location, Contact, Last Updated)
├── Professional Summary
├── Global Skills Inventory
│   ├── Languages & Runtimes (table)
│   ├── Frameworks & Libraries (table)
│   ├── Auth & Security (bullets)
│   ├── APIs & Integrations (bullets by category)
│   ├── DevOps & Infrastructure (bullets)
│   ├── Workflow Automation (bullets)
│   ├── Tools & Environment (bullets)
│   └── Open Source & Side Projects (bullets)
├── Career Narrative
│   ├── [Employer 1] | [Role] | [Dates]
│   │   ├── What I Was Hired to Do
│   │   ├── What I Actually Did
│   │   ├── Stack Used
│   │   ├── Key Technical Contributions
│   │   ├── Problems Solved
│   │   ├── Outcomes & Metrics
│   │   ├── Leadership & Collaboration
│   │   ├── Lessons Learned
│   │   └── Reusable Resume Bullets (4 variants)
│   └── [Employer 2...N]
└── Keyword Cloud (flat comma-separated list)
```

---

## n8n Integration Reminder

Once `super-resume.md` is complete:

- Store it in a **private GitHub Gist** or private repo (`super-resume` or similar)
- In your n8n workflow, use a **GitHub node** or **HTTP Request node** to fetch the raw Markdown content
- The **Keyword Cloud** section at the bottom is designed for regex/keyword matching in n8n's Code node
- Feed the relevant employer blocks + skills section into the LLM tailoring node for each job description

---

_Super-resume interview plan — fill in your name and date in the header above._
