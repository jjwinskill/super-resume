# Super-Resume Employer Block Schema

Use this schema to produce the Markdown output block after each employer interview session. Fill in every field that was mentioned; mark fields explicitly as `[NOT DISCUSSED]` if they were not covered so a future session can fill them in.

---

## Template

```markdown
### [Company/Client Name] | [Role Title] | [Start Date] – [End Date or "Present"]

**Engagement Type:** [FTE / Contract / Agency Client / Freelance]
**Industry:** [e.g., E-commerce, FinTech, Healthcare, SaaS, Agency]
**Team Size:** [Solo / Team of N / Led a team of N]
**Client-Facing:** [Yes / No / Partial]

#### What I Was Hired to Do
[1-2 sentences describing the original scope or job description]

#### What I Actually Did
[Bullet list of specific tasks and responsibilities, as detailed as possible]
- [Technology or system worked on] — [what was done and why]
- ...

#### Stack Used
- **Languages:** [e.g., TypeScript, JavaScript, Python]
- **Frameworks:** [e.g., React, Vite, Next.js, Express, React Router 7]
- **Auth:** [e.g., Auth0, OAuth2 PKCE, JWT, session-based]
- **Databases:** [e.g., PostgreSQL, MongoDB, Redis]
- **DevOps/Infra:** [e.g., Docker, GitHub Actions, AWS EC2, Nginx]
- **APIs & Integrations:** [e.g., Stripe, Twilio, GitHub API, custom REST]
- **Tooling:** [e.g., VSCode, Figma, n8n, Postman]
- **Other:** [anything notable not covered above]

#### Key Technical Contributions
[Narrative paragraph or detailed bullets about the most significant technical work. Be specific — name the system, the problem, the approach, and the outcome.]

#### Problems Solved
[Specific technical or organizational problems solved. Focus on non-obvious challenges.]
- Problem: [describe it]
  Solution: [what you did]
  Outcome: [what improved]

#### Outcomes & Metrics
[Any quantifiable results. If no hard numbers, describe qualitative improvements.]
- [metric or outcome]
- ...

#### Leadership & Collaboration
[Describe team dynamics, client communication, mentorship, or architectural ownership]

#### Lessons Learned / Would Do Differently
[Optional — useful for behavioral interview prep]

#### Reusable Resume Bullets
Generate 4 variants of the best bullet point from this engagement, optimized for different contexts:

- **ATS/Keyword-focused:** [Lead with action verb + technology + metric]
- **Impact-focused:** [Lead with business outcome, then how]
- **Technical depth:** [Lead with what you built, then why it mattered]
- **Leadership/scope:** [Lead with team or project scope, then contribution]
```

---

## Notes for Claude

- Always generate all 4 resume bullet variants even if the user didn't explicitly ask
- If a metric wasn't mentioned, use approximate language: "reduced load time significantly", "supported [type of] scale", "eliminated manual process"
- Keep bullet points under 2 lines; pack them with action verbs and proper nouns
- Avoid generic phrases: "worked on", "helped with", "involved in" — replace with: "architected", "implemented", "migrated", "debugged", "automated", "integrated", "optimized"
- Flag any field marked [NOT DISCUSSED] at the end of the block so the user knows to revisit it
