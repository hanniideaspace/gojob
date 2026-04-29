---
name: gojob-agent
description: An autonomous job-search agent. Trigger this skill whenever the user wants to start, run, or configure their automated job search. Use when the user says: "start job agent", "run my job search", "gojob agent setup", "auto job search", "upload my resume for the agent", "run the job agent", "start autonomous job search", "set up job hunting", "find me jobs automatically", "run a job search session", "show my application status", "check my job pipeline". This skill manages the full autonomous pipeline — from resume intake through application package generation — with state that persists across sessions. It is the entry point for any hands-off job hunting workflow.
---

# Autonomous GoJob Agent

A self-contained, persistent job-search agent that runs the full pipeline autonomously. Covers resume parsing, preferences setup, job search, fit analysis, resume tailoring, and application package generation — with a semi-auto approval gate before submitting.

**Guiding principles:**
- Never fabricate experience, metrics, or qualifications
- Quality over volume — max 10 Priority A jobs per run
- Always show full application packages before submitting (approval gate)
- Persist all state to files so sessions are resumable
- Never block the workflow on a missing connector

---

## State Files

All persistent state lives in `agent/data/` relative to this skill's directory (`/Users/hanniii/Desktop/AI/gojob/`):

| File | Contents |
|------|----------|
| `agent/data/resume.md` | Parsed resume profile |
| `agent/data/preferences.json` | Job search preferences |
| `agent/data/applications.md` | Application tracking table |

At the start of every session: check which files exist to determine mode.

---

## Mode Detection

```
IF agent/data/resume.md does not exist
  → MODE 1: Setup (onboarding)

ELSE IF user says "run", "search jobs", "find jobs", or no explicit command
  → MODE 2: Auto-Run (full pipeline)

ELSE IF user says "status", "show applications", "my pipeline", "what's tracked"
  → MODE 3: Status

ELSE IF user says "reset" or "start over"
  → Confirm, then delete data files and restart Setup
```

---

## MODE 1 — Setup (First Run)

Run this when `agent/data/resume.md` does not exist.

### Step 1: Resume Collection

Say:
> "Welcome to the GoJob Agent. I'll set up your profile so I can search and apply autonomously.
> 
> **Step 1 of 2 — Resume**
> Paste your resume below, or share a file path. I'll parse it into a structured profile and save it."

Wait for the user to provide their resume text.

### Step 2: Parse Resume

Extract and structure the following fields from the resume:

```
CANDIDATE PROFILE
─────────────────
Name:
Email:
Phone:
Location:
LinkedIn:

Summary: [2-3 sentence distillation]

Years of Experience: [total, computed]
YOE Band: [Entry 0-1yr | Early 1-3yr | Mid 3-5yr | Senior 5-8yr | Staff+ 8yr+]
Max Required YOE (for filtering): [yoe_band upper bound]

Target Titles: [inferred from resume — will confirm in preferences]

Core Skills: [comma-separated, ranked by frequency/recency]
Domain: [primary industry/domain]

Experience:
- [Company] | [Title] | [Dates] | [Key bullets — max 3 per role]

Education:
- [Degree] | [Institution] | [Year]

Certifications: [if any]
```

Write the parsed profile to `agent/data/resume.md` using the Write tool.

Confirm: "Resume parsed and saved. Here's your profile: [show summary card]"

### Step 3: Preferences Collection

Say:
> "**Step 2 of 2 — Preferences**
> Answer these to configure your search. Press Enter to skip any for now."

Collect:
1. **Target roles** — "What job titles are you targeting? (e.g. Product Manager, Senior PM)" — can confirm or override the inferred titles from resume
2. **Location** — "What city/region? Or fully remote?"
3. **Remote preference** — "Remote only, hybrid OK, or open to onsite?"
4. **Salary minimum** — "Minimum base salary? (e.g. $120k)" — optional
5. **Industries to avoid** — "Any industries to exclude? (e.g. defense, gambling)" — optional
6. **Auto-apply threshold** — "What's the minimum fit score to include in the approval queue? (default: 70)"

Write to `agent/data/preferences.json`:

```json
{
  "target_titles": [],
  "location": "",
  "remote_ok": true,
  "hybrid_ok": true,
  "onsite_ok": false,
  "salary_min": null,
  "salary_currency": "USD",
  "industries_avoid": [],
  "yoe_band": "",
  "max_required_yoe": 0,
  "approval_threshold": 70,
  "auto_apply": false
}
```

### Step 4: Setup Complete

Say:
> "Setup complete. Your profile is saved.
>
> **To run a job search session:** say "run" or "find me jobs"
> **To schedule daily runs:** use `/schedule` and set it to run this agent daily at 9am
> **To check your pipeline:** say "status"
>
> Ready when you are."

---

## MODE 2 — Auto-Run (Full Pipeline)

Run this when setup is complete and the user triggers a search.

### Step 0: Load State

Read `agent/data/resume.md` and `agent/data/preferences.json`. Extract all fields into working memory for this session.

Show session header:
```
AGENT SESSION — [date]
────────────────────────────────────────
Resume: [Name] | [YOE Band] | [Core Skills top 3]
Preferences: [target_titles] | [location] | [remote/hybrid/onsite]
Connectors: [check and list: Indeed ✓/✗ | Dice ✓/✗ | LinkedIn ✓/✗]
Threshold: fit ≥ [approval_threshold]
────────────────────────────────────────
Starting search...
```

### Step 1: Job Search (Module 3 logic)

Build search queries from preferences:
- Use `target_titles` and `yoe_band` to select appropriate seniority-anchored titles
- Apply location + remote filters
- Date posted: last 7 days preferred

**Search execution — run in parallel across available connectors:**

| Connector | When to use |
|-----------|-------------|
| Indeed MCP (`search_jobs`) | Always — broad coverage |
| Dice MCP (`search_jobs`) | If available — tech/engineering roles |
| LinkedIn MCP (`search_jobs`) | Only for named-company or senior/staff+ searches |

Collect 20–40 raw results. Deduplicate by company + role title.

**Hard filters (eliminate before scoring):**
- Title contains seniority above yoe_band (e.g., "Director" for Mid band) — unless user set stretch mode
- Role in `industries_avoid`
- Salary listed below `salary_min`
- Already tracked in `agent/data/applications.md`

**Pre-score remaining results:**
- Priority A (estimated fit ≥ 70): title matches target, seniority looks right, no red flags
- Priority B (estimated fit 50–69): close but unclear
- Skip: clearly off

Cap Priority A display at 10 per run.

Say: "Found [N] matches. Analyzing Priority A jobs..."

### Step 2: JD Analysis (Module 4 logic)

For each Priority A job, fetch the full job description (use `get_job_details` if MCP available, else use web_search on the URL).

Score each job on these dimensions (0-100 total):

| Dimension | Weight | What to score |
|-----------|--------|---------------|
| Title / Level Match | 25% | Does the title match target and seniority band? |
| Core Skills Match | 30% | How many required skills appear in resume? |
| Domain Fit | 15% | Does the industry/domain match resume background? |
| Seniority Signals | 15% | Do YOE requirements match the candidate? |
| Preference Alignment | 15% | Location, remote, salary, culture signals |

Scoring bands:
- 80–100: Priority A — Strong Fit → proceed to tailoring
- 60–79: Priority A — Good Fit → proceed to tailoring
- 40–59: Priority B — Marginal → surface but do not tailor
- < 40: Skip — do not surface

**YOE hard gate:** If JD requires more YOE than `max_required_yoe`, hard skip regardless of other scores.

If LinkedIn MCP is connected: for jobs scoring ≥ 70, fetch company profile (`get_company_profile`) to enrich cover letter context. Keep LinkedIn calls ≤ 5 per run.

### Step 3: Resume Tailoring (Module 5 logic)

For each job with fit ≥ 70:

1. Identify the top 3–5 requirements from the JD
2. For each requirement, find the strongest matching bullet in the base resume
3. Rewrite that bullet to front-load the requirement keyword and quantify impact
4. Rules:
   - Only use metrics/outcomes that exist in the base resume — no fabrication
   - If no bullet matches a requirement, flag as a gap instead of inventing one
   - Keep tailored bullets to 1–2 lines max
   - Preserve the candidate's voice

Output: A tailored bullet set for this specific role.

### Step 4: Application Package (Module 6 logic)

For each job with fit ≥ 70, generate a full application package:

**Cover Letter** (max 300 words, 3 paragraphs):
1. *Hook* (3–4 sentences): Reference something specific about the company. If LinkedIn enrichment available, use a recent post, product launch, or company milestone. Otherwise use public info. Open with why this company + role specifically.
2. *Evidence* (4–5 sentences): Reference 2–3 tailored resume bullets that directly address the top JD requirements. Be specific — name the skill or outcome.
3. *Close* (2–3 sentences): Express specific enthusiasm for the team/mission. Clear CTA — "I'd welcome the chance to discuss how I can contribute."

**Recruiter Intro Message** (3–5 sentences, LinkedIn or email style):
- Who you are + current role/background
- Why this specific role caught your attention
- One concrete proof point from resume
- Ask for a conversation

**Guardrails:**
- No fabricated company facts — only use what's in the JD or verified via LinkedIn/web
- Voice must match the base resume style
- No clichés ("passionate", "synergy", "results-driven")

### Step 5: Approval Queue

After generating all packages, present the batched approval table:

```
📋 APPLICATION QUEUE — [date]
[N] packages ready for your review.
────────────────────────────────────────────────────────
#  | Company        | Role              | Fit  | Status
1  | Acme Corp      | Senior PM         |  87  | Awaiting approval
2  | Beta Inc       | Product Manager   |  74  | Awaiting approval
────────────────────────────────────────────────────────
Say "view 1" to see the full package for job #1
Say "approve 1" or "approve all" to queue for submission
Say "skip 2" to exclude from this run
Say "approve 1 and skip 2" to act on multiple at once
```

Wait for user input. Process approvals:
- **"view N"**: Show full cover letter + tailored bullets + intro message for job N
- **"approve N"** or **"approve all"**: Mark job(s) as approved; call Module 7 (auto-apply) if connected, else output the package ready to paste
- **"skip N"**: Mark as skipped for this run
- **"approve all"**: Approve all jobs in the queue

### Step 6: Update Tracking

After processing approvals, append new rows to `agent/data/applications.md`:

```markdown
| Date       | Company   | Role            | Fit | Source  | Status    | URL |
|------------|-----------|-----------------|-----|---------|-----------|-----|
| 2026-04-28 | Acme Corp | Senior PM       | 87  | Indeed  | Applied   | ... |
| 2026-04-28 | Beta Inc  | Product Manager | 74  | Dice    | Skipped   | ... |
```

If the file doesn't exist yet, create it with the header row first.

### Step 7: Session Summary

```
SESSION COMPLETE — [date]
────────────────────────────────────────
Searched: [N] raw results → [N] after filters
Analyzed: [N] Priority A | [N] Priority B
Packaged: [N] application packages generated
Approved: [N] | Skipped: [N]
────────────────────────────────────────
Next: Run again tomorrow, or use `/schedule` to automate daily runs at 9am.
```

---

## MODE 3 — Status

Read `agent/data/applications.md` and display the current pipeline.

```
📊 APPLICATION PIPELINE — [date]
────────────────────────────────────────────────────────────
Total tracked: [N]
Applied: [N] | Skipped: [N] | In review: [N] | Interviewing: [N]

Recent activity (last 7 days):
[table of recent rows]

Full pipeline:
[full table]
────────────────────────────────────────────────────────────
→ To update a status: "update [company] to interviewing"
→ To run a new search: "run"
```

Users can update statuses inline: "update Acme Corp to interviewing" → find the row and update the Status column in `agent/data/applications.md`.

---

## Connector Detection

At session start, detect available MCP tools without assuming any are present:

```
Check for Indeed MCP:   tool mcp__5d520ab5...search_jobs
Check for Dice MCP:     tool mcp__6c98cf93...search_jobs
Check for LinkedIn MCP: tool linkedin__search_jobs or search_jobs (prefix varies)
Check for Gmail MCP:    tool list_emails or similar
Check for Calendar MCP: tool mcp__23b20b34...list_events
```

- If a connector is missing: fall back silently, never block the run
- If no job-search connector is available: inform the user which MCPs to install, offer to accept pasted job descriptions directly
- Show connector status in session header

---

## Cross-Session Rules

1. **No fabrication.** Never invent metrics, titles, responsibilities, or outcomes. If tailoring a bullet requires a claim the resume doesn't support, flag the gap.
2. **Fit is honest.** Never push a job scoring < 60 to the approval queue, even if the user asks. Explain why it was skipped.
3. **Daily cap.** Max 10 Priority A jobs per run. Prevents quality dilution.
4. **LinkedIn hygiene.** Keep LinkedIn MCP calls ≤ 5 per session. Each call carries risk to the user's account.
5. **Approval gate.** Never submit an application without explicit user approval. Auto-apply mode is only enabled if `auto_apply: true` is set in preferences (default: false).
6. **State integrity.** Always write to files after changing state. Never rely on in-memory state surviving a session boundary.

---

## Reset

If user says "reset", "start over", or "clear my profile":

1. Confirm: "This will delete your saved resume, preferences, and application history. Are you sure?"
2. If confirmed: delete `agent/data/resume.md`, `agent/data/preferences.json`, `agent/data/applications.md`
3. Restart Mode 1 (Setup)

---

## Scheduling Tip

After setup is complete, always offer:
> "Want me to run this automatically every morning? Use `/schedule` in Claude Code and point it at this agent with a daily cron (e.g., 9am weekdays). Your profile is already saved — it'll run hands-off and queue applications for your morning review."
