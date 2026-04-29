# GoJob — Autonomous Job Search Agent for Claude

GoJob is a modular, agentic job search skill for Claude. It takes you from resume upload to tailored application packages — with you in control of how much autonomy you grant.

## What it does

- **Parses your resume** into a structured profile used for all tailoring and fit scoring
- **Searches jobs** across Indeed, Dice, and LinkedIn (with MCP connectors)
- **Scores every JD** against your resume with an honest fit score (0–100)
- **Tailors your resume bullets** to match each job's language and keywords — without fabricating anything
- **Writes cover letters and recruiter intros** grounded in your real experience
- **Tracks applications** across sessions so nothing falls through the cracks
- **Preps you for interviews** with role-specific question scripts

**Guiding principles:**
- Never fabricate experience, metrics, or qualifications
- Quality over volume — max 10 Priority A jobs per day
- Always show the full package before submitting — you approve every application
- Persistent state across sessions — pick up where you left off

---

## Modules

| # | Module | What it does |
|---|--------|-------------|
| 1 | Resume Intake | Parses your resume into a structured profile |
| 2 | Preferences | Sets job titles, location, salary, company size |
| 3 | Job Search | Searches Indeed, Dice, LinkedIn; filters and ranks results |
| 4 | JD Analysis | Scores each job 0–100 against your resume |
| 5 | Resume Tailoring | Rewrites bullets to match the JD — no fabrication |
| 6 | Application Prep | Cover letter + recruiter intro message |
| 7 | Auto Apply | Browser-assisted application submission |
| 8 | Tracking | Application pipeline management |
| 9 | Email Monitoring | Handles recruiter email responses |
| 10 | Interview Prep | Role-specific question scripts and talking points |

---

## Installation

### Option A — Claude.ai (easiest)

1. Go to **Claude.ai → Settings → Skills**
2. Upload `agent/SKILL.md` as a new skill
3. Start a conversation and say **"start job agent"**

### Option B — Claude Code

1. Clone this repo:
   ```bash
   git clone https://github.com/hanniideaspace/gojob.git
   ```
2. Open the folder in Claude Code
3. Say **"start job agent"** or **"run my job search"**

### Option C — LinkedIn MCP patch (optional upgrade)

The `files/` folder contains an optional patch that adds LinkedIn as a job source when [`linkedin-mcp-server`](https://github.com/adhikasp/mcp-linkedin) is connected.

To apply it, replace these files in your skill:
- `SKILL.md`
- `modules/03-job-search.md`
- `modules/04-jd-analysis.md`
- `modules/06-application-prep.md`

See `files/README.md` for full instructions.

---

## Recommended MCP Connectors

GoJob works without any connectors, but these unlock more automation:

| Connector | What it enables |
|-----------|----------------|
| Indeed MCP | Direct job search with filters |
| Dice MCP | Tech-focused job search |
| LinkedIn MCP | Senior/named-company searches + company signals |
| Google Drive | Read job tracker sheets |
| Browser (Claude in Chrome) | Navigate to job pages, initiate applications |

---

## Quick Start

```
You: start job agent
Claude: uploads resume parsing flow...

You: [upload your resume PDF]
Claude: parses and confirms profile

You: find me jobs in the Bay Area, remote ok, $80k+
Claude: searches → returns ranked Priority A list

You: analyze all Priority A and tailor my resume
Claude: scores each JD, rewrites bullets, generates cover letters

You: apply to [job]
Claude: navigates to job page, prepares package, hands off for submit
```

---

## What GoJob won't do

- Fabricate metrics, titles, or experience you don't have
- Submit applications without showing you the full package first
- Apply to jobs with a fit score below 70 (unless you override)
- Enter sensitive personal or financial data on your behalf

---

## State files

GoJob persists your session in `agent/data/` (gitignored — never shared):

| File | Contents |
|------|----------|
| `resume.md` | Parsed resume profile |
| `preferences.json` | Job search criteria |
| `applications.md` | Application tracking table |

---

## License

MIT — use it, fork it, build on it.

---

Built with [Claude](https://claude.ai) · Made by [@hanniideaspace](https://github.com/hanniideaspace)
