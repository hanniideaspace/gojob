# Module 4: Job Description Analysis

Read and deeply analyze a job description, then score it against the user's parsed resume and preferences. This module gates which jobs receive tailoring effort.

---

## Input

Either:
- A job URL (fetch full text)
- Pasted JD text
- A job from the Module 3 results list

---

## Optional: Company Enrichment (LinkedIn MCP)

If LinkedIn MCP is connected **and** the candidate is seriously considering this role (Priority A pre-score), enrich the analysis with company context:

```
get_company_profile(company_linkedin_url) → industry, size, recent growth, leadership signals
get_company_posts(company_linkedin_url, limit=5) → recent strategic focus, product launches, hiring messaging
```

Use this enrichment to:
- Refine the seniority signals read (a startup "Senior" ≠ a Fortune 500 "Senior")
- Catch red flags the JD doesn't mention (recent layoffs, leadership churn, pivots)
- Sharpen the cover letter hook in Module 6 (a real, specific company reference beats generic enthusiasm)

**Do not enrich every JD** — only Priority A candidates the user is actively pursuing. One company profile call per role, max. Skip enrichment entirely if LinkedIn MCP isn't connected; the analysis still works.

---

## Extraction Pass

From the full JD text, extract:

### Role Metadata
```
company_name
role_title
seniority_level (inferred: IC / Senior / Manager / Director / VP)
location + work_arrangement
salary_range (if listed)
visa_sponsorship (if mentioned)
team_size / org_context (if mentioned)
```

### Responsibilities
List the core things this person will own/do. Flag:
- **Must-do:** clearly primary responsibilities
- **Nice-to-have:** listed but feel secondary

### Qualifications
```
required: [what they say is required]
preferred: [what they say is preferred]
inferred_required: [things implied but not stated — e.g., if "5+ years" and "lead teams" both appear, management experience is effectively required]
```

### Keywords & Signals
```
technical_keywords: [tools, platforms, languages, methods]
domain_keywords: [business terms, industry jargon]
action_verbs: [how they describe the work — "drive", "own", "partner", "scale"]
outcome_language: [how success is framed — "improve retention", "reduce churn", "ship features"]
seniority_signals: [cross-functional, P&L, executive visibility, etc.]
red_flags: [on-call, heavy travel, unclear scope, overly broad JD, etc.]
```

### Optional: Company Context (if LinkedIn enrichment ran)
```
company_size: [employees]
industry: [sector]
recent_signals: [posts/news from last 30 days — product launches, funding, hiring waves, layoffs]
leadership_visibility: [active executives, hiring manager identifiable]
```

---

## Fit Scoring (0–100)

### Step 0 — YOE Hard Gate (run BEFORE scoring)

Extract the years of experience required from the JD:
```
jd_required_yoe: look for "X+ years", "minimum X years", "at least X years of experience"
jd_seniority_title: Senior / Manager / Director / etc. in the job title itself
```

Compare against candidate's `max_required_yoe` from Module 1:

| Condition | Action |
|-----------|--------|
| JD requires > max_required_yoe | **HARD SKIP** — do not score, do not surface as Priority A or B |
| JD title contains "Senior/Manager/Director/VP" and candidate is Entry or Early band | **HARD SKIP** unless user explicitly asked to stretch |
| JD requires ≤ max_required_yoe | Proceed to scoring below |

**If Hard Skip triggered:** output only:
```
⛔ SKIPPED: [Role] @ [Company]
Reason: Requires [X] years / [Senior/Manager] level — candidate has [Y] years ([band] band).
Not surfaced. → Next job?
```
Do not run the full scoring rubric. Do not suggest tailoring.

---

### Scoring Rubric (only run if YOE gate passes)

Score the job against the user's parsed resume profile. Use this rubric:

| Dimension | Weight | How to Score |
|-----------|--------|-------------|
| Title / Level Match | 25% | Exact level match = 25, one level below candidate (too junior) = 15, one level above (stretch) = 10, two+ levels off = 0 |
| Core Skills Match | 30% | % of required skills user has evidence of |
| Domain / Industry Match | 15% | Direct match = 15, adjacent = 8, unrelated = 0 |
| Seniority Signals Match | 15% | User's inferred seniority vs. JD signals |
| Preferences Match | 15% | Location, remote, salary, visa, industry all checked |

**Score interpretation:**
- 80–100: Priority A — strong fit, high confidence
- 60–79: Priority A — good fit, some gaps worth noting
- 40–59: Priority B — partial fit, significant gap in at least one dimension
- < 40: Skip — don't invest tailoring effort

---

## Output Format

```
📋 JD ANALYSIS: [Role] @ [Company]
Posted: [date] | [location] | [arrangement]
Salary: [$range or "not listed"] | Visa: [yes/no/not mentioned]
Company: [size, industry, recent signal — only if LinkedIn enrichment ran]
───────────────────────────────────────────────────────────────
FIT SCORE: [N]/100 → [Priority A / Priority B / Skip]

WHAT THEY NEED                    WHAT YOU HAVE
─────────────────────────────── ──────────────────────────────
✅ [skill/req they need]         ✅ [where it appears in resume]
✅ [another req]                 ✅ [evidence]
⚠️  [req they need]              ⚠️  [partial match — explain]
❌ [req they need]               ❌ [gap — not in resume]

KEYWORDS TO HIT: [list of must-use terms]
RED FLAGS: [any concerns — or "None"]
COMPANY HOOK: [specific recent signal usable in cover letter — only if enriched]
───────────────────────────────────────────────────────────────
RECOMMENDATION: [Apply / Consider / Skip]
Reason: [1–2 sentences]

→ Tailor resume for this role? (→ Module 5)
→ Skip and go to next job?
```

---

## When to Recommend Skip

Skip if any of the following:
- Fit score < 40
- A hard deal-breaker is present (e.g., requires visa sponsorship, but user needs it and it's not offered)
- The JD is so vague that tailoring would be guesswork
- The role is a clear demotion with no strategic reason
- Company enrichment surfaced a serious red flag (recent mass layoffs, executive exodus, public scandal)

Always explain the skip reason. Don't just say "not a fit."
