# Global Skills Inventory — Interview Guide

Run this session after all employer blocks are complete. This builds the top-level skills inventory that appears at the beginning of the super-resume and is used by the n8n workflow to quickly match against job descriptions.

---

## Section 1: Languages & Runtimes

Ask:

- "What languages have you written production code in?"
- "Which of those do you consider yourself strongest in right now?"
- "Are there any you've used heavily in the past but would rather not use again?"

Capture:

- Language name
- Self-rated proficiency: [Expert / Proficient / Familiar / Rusty]
- Approximate years of use
- Context (e.g., "TypeScript — primary language, 6 years, full-stack")

---

## Section 2: Frameworks & Libraries

Ask:

- "What frontend frameworks have you shipped with?"
- "What backend frameworks — Express, Hono, Fastify, Koa, NestJS, anything else?"
- "Any meta-frameworks — Next.js, React Router 7, Remix, SvelteKit?"
- "What testing frameworks have you used? Unit, integration, e2e?"

Capture for each:

- Framework name
- Frontend / Backend / Both
- Proficiency level
- Notable use case

---

## Section 3: Auth & Security

Ask:

- "Walk me through the auth patterns you've implemented. OAuth2, OIDC, PKCE, M2M — what have you actually wired up?"
- "Have you used Auth0 specifically? Which flows — Authorization Code, PKCE, Client Credentials?"
- "Any custom rules, actions, or hooks in Auth0?"
- "Have you implemented MFA, SSO, or role-based access control?"
- "Any experience with JWT signing, refresh token rotation, or session management?"

Capture:

- Auth provider(s) (Auth0, Cognito, Supabase Auth, custom, etc.)
- OAuth2 flows implemented
- Security features built (MFA, RBAC, token refresh, etc.)

---

## Section 4: APIs & Integrations

Ask:

- "What third-party APIs have you integrated? Think payments, communication, data, identity."
- "Have you designed and documented REST APIs? Any OpenAPI/Swagger spec work?"
- "Any GraphQL — client-side consumption or server-side schema design?"
- "Webhooks — sent or received?"
- "Any real-time work — WebSockets, SSE, long polling?"

Capture:

- API name and category
- Direction (consumed / built / both)
- Notable complexity or volume

---

## Section 5: DevOps & Infrastructure

Ask:

- "What does your typical deployment pipeline look like?"
- "What CI/CD tools have you used — GitHub Actions, CircleCI, Jenkins, anything else?"
- "Docker — are you writing Dockerfiles, Compose files, or managing multi-container setups?"
- "Any cloud experience — AWS, GCP, Azure, Vercel, Cloudflare?"
- "Have you managed databases in production — migrations, backups, performance?"

Capture:

- CI/CD tools
- Container tools (Docker, Compose, Kubernetes if applicable)
- Cloud providers and specific services used
- Database management experience

---

## Section 6: Workflow Automation

Ask:

- "Tell me about your n8n experience. What kinds of workflows have you built?"
- "What categories of automation — HR, API integrations, data pipelines, notifications?"
- "How complex are the workflows? Single-trigger linear, or branching multi-step?"
- "Have you used n8n's code nodes, webhooks, or custom HTTP request nodes?"
- "Any other automation tools — Zapier, Make, custom scripts?"

Capture:

- n8n workflow categories built
- Complexity level
- Notable integrations or triggers
- Business impact (what was automated, what was saved)

---

## Section 7: Tools & Environment

Ask:

- "What's your day-to-day dev environment look like?"
- "Which IDE and how do you use it — extensions, agents, copilot-style tools?"
- "How do you manage local vs cloud dev — GitHub Codespaces, local Docker, both?"
- "What project management or design tools do you work with — Jira, Linear, Notion, Figma?"
- "Any MCP servers or AI tooling integrated into your workflow?"

Capture:

- Primary IDE and notable customizations
- Dev environment setup
- Project/design tools
- AI tooling in use

---

## Section 8: Open Source & Side Projects

Ask:

- "Any open source contributions — PRs merged, repos maintained?"
- "Any side projects that involved meaningful technical work?"
- "GitHub profile active? Public repos you'd want a hiring manager to see?"

Capture:

- Project name and brief description
- Technologies used
- Role (creator / contributor)
- Link if public

---

## Output Format

After this session, produce a `## Global Skills Inventory` section in the super-resume using this structure:

```markdown
## Global Skills Inventory

### Languages & Runtimes

| Language   | Proficiency                              | Years | Notes     |
| ---------- | ---------------------------------------- | ----- | --------- |
| [Language] | [Expert / Proficient / Familiar / Rusty] | [N]   | [Context] |
| ...        | ...                                      | ...   | ...       |

### Frameworks

| Framework   | Type                        | Proficiency   | Notes              |
| ----------- | --------------------------- | ------------- | ------------------ |
| [Framework] | [Frontend / Backend / Both] | [Proficiency] | [Notable use case] |
| ...         | ...                         | ...           | ...                |

### Auth & Security

[Bullet list of auth systems, flows, and features implemented]

### APIs & Integrations

[Bullet list by category: Payments, Communications, Identity, Data, etc.]

### DevOps & Infrastructure

[Bullet list: CI/CD tools, cloud providers, container tools, services]

### Workflow Automation

[Bullet list: platforms used, workflow categories, business outcomes]

### Tools & Environment

[Bullet list: IDE setup, dev environment, project tools, AI tooling]

### Open Source & Side Projects

[Bullet list with brief descriptions and links]
```
