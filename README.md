# ai-pm-portfolio

Case studies from AI/agentic products I've built end-to-end - architecture decisions, security practices, and deployment process, documented for anyone evaluating the technical judgment behind each build.

Each folder covers one project: what it does, the tech stack and why, the non-obvious decisions made during planning, and what broke on the way to production.

### Projects
| Project	| Description	| Live	| Repo | SubStack | Tech Stack |
|---|---|---|---|---|---|
| ContractIQ |	AI-powered contract review — upload an NDA/MSA, get key terms extracted with page-level citations and confidence scores, ask grounded follow-up questions	| [contractiq-sanjay.netlify.app](https://contractiq-sanjay.netlify.app/)	| [dev-os](https://github.com/Sanjayh1/dev-os) | [ContractIQ](https://substack.com/home/post/p-208920918) | Next.js, Supabase, GPT-4o, Netlify |
| Riskr |	Supply chain risk intelligence agent that monitors live weather, news, commodities, and currency signals to generate prioritized risk recommendations with agentic LLM reasoning	| [Loom](https://www.loom.com/share/97e6b5e7decb47ab88f5e1804127685b) |  | | n8n, React, API Gateway, Claude Code Sonnet 5, GPT-4o mini, Vercel, n8n Evaluation Trigger |
| Second Brain |	Build a Second Brain that runs like a real personal operating system with automated workflow	| 	| [dev-os](https://github.com/Sanjayh1/dev-os) |  | MCP Server, Snowflake, Obsidian, Composio, Apify, Claude Code |
| [PM Automation OS](pm-automation-os/README.md) | Toolkit of Claude prompts, goals, and recurring loops for PM work such as weekly business reviews, interview synthesis, and backlog triage. I tested the weekly review loop over four runs and tightened its rule for when a report is ready to send |  | [PM-automation-OS](https://github.com/Sanjayh1/PM-automation-OS) |  | Claude, Claude Routines, Markdown |

More projects added as they ship.

### PM automation

| Project | Description | What I added | Repo |
|---|---|---|---|
| [PM Automation OS](pm-automation-os/README.md) | Toolkit of Claude prompts, goals, and recurring loops for PM work such as weekly business reviews, interview synthesis, backlog triage, and competitor monitoring. Maps 20 common tasks to the type of automation that fits. Based on a PM automation webinar | Tested the weekly business review loop over four runs, found inconsistent send decisions, and retested with a clearer rule | [PM-automation-OS](https://github.com/Sanjayh1/PM-automation-OS) |
### About

Senior PM/TPM background in AI/ML platforms — currently building hands-on with agentic coding tools (Claude Code) to pair product judgment with real, shipped implementation. Each case study here documents the actual build process: PRD → architecture decisions → implementation → security review → deployment, including the parts that didn't go smoothly the first time.

Connect: [LinkedIn](https://www.linkedin.com/in/sanjayharkawat) · [Substack](https://substack.com/@sanjayharkawat)
