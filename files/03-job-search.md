# Module 3: Job Search

Search for relevant jobs using available tools and connections, then return a ranked, filtered list ready for JD analysis.

---

## Available Search Sources

Use whichever tools/MCP connectors are connected in this session. Check session context for active connectors before searching.

| Source | Type | Notes |
|--------|------|-------|
| Indeed MCP | MCP tool | General jobs — broad coverage |
| Dice MCP | MCP tool | Tech jobs — strong for engineering/data roles |
| LinkedIn MCP | MCP tool (optional) | LinkedIn job postings — strong recruiter signal, often best for senior/named-company roles |
| Web Search | Fallback | Use for Greenhouse, Lever, Workday postings if no MCP fits |
| Direct URL | Fallback | User provides a specific job URL |

**Priority order:**
1. If LinkedIn MCP is connected, use it for **named-company searches** and **senior roles** (recruiters surface more on LinkedIn).
2. Use Indeed MCP for broad coverage and high volume.
3. Use Dice MCP for tech-specific roles.
4. Fall back to web search only if no MCP covers the target.

**Combining sources:** Run searches in parallel across connected MCPs, then dedupe by company + role title before scoring. Don't surface the same job twice just because it appears on multiple platforms.

---

## LinkedIn MCP — When and How to Use It

**Use LinkedIn MCP search_jobs when:**
- User wants jobs at specific named companies
- Searching for senior / management / staff+ level roles
- Searching for roles in industries where recruiter activity matters (tech, finance, consulting, biotech)
- User explicitly requests LinkedIn results

**Don't use it when:**
- Indeed/Dice already returned 20+ strong matches (saves your LinkedIn account from extra exposure)
- User is doing exploratory volume search across many titles
- Target roles are entry-level and high-volume (Indeed is better)

**Tool calls:**
- `search_jobs(keywords, location, ...)` — primary job search
- `get_job_details(job_id)` — only call this on jobs you're going to surface; full JD reading happens in Module 4
- `get_company_profile(company_url)` — only when user is comparing employers or asks about a specific company

**Hygiene:** Keep total LinkedIn calls per session in the single digits. Each scrape carries small risk to the user's account.

---

## Search Strategy

### Build Search Queries

**Step 0 — Retrieve level profile from Module 1 before building any query:**
```
yoe_band, max_required_yoe, years_of_experience → required inputs
```
These gate which titles and seniority levels are even searched. Never skip this step.

**Level-Anchored Title Map** — use ONLY titles appropriate for the candidate's yoe_band:

| yoe_band | Search for these title patterns | Avoid these |
|----------|--------------------------------|-------------|
| Entry (0–1yr) | Coordinator, Associate, Analyst I, Junior Specialist | Senior, Manager, Director, Lead |
| Early (1–3yr) | Specialist, Analyst, Associate, Coordinator | Senior Manager, Director, Sr. Analyst |
| Mid (3–5yr) | Senior Analyst, Senior Specialist, Manager, Lead | Director, VP, Principal |
| Senior (5–8yr) | Senior Manager, Manager II, Staff, Principal Analyst | Director (unless explicitly stretching), VP |
| Staff+ (8yr+) | Director, Group Manager, Principal | VP, C-Suite (unless targeting) |

From the user's preferences (Module 2), construct targeted queries:

```
For each target_title appropriate to yoe_band:
  query = "{level-appropriate title}" + location filter + work_arrangement filter
  
Run 1–3 queries per title to get sufficient volume.
Deduplicate results by company + role.
```

Refine with filters where the platform supports it:
- Date posted: last 7 days (prefer fresh postings)
- Experience level: match yoe_band — do NOT search "Senior" or "Manager" levels for Early/Entry candidates
- Remote/onsite: match work_arrangement

### Volume Target
Aim for **20–40 raw results** before filtering. More isn't better — quality filtering is the next step.

---

## Filtering Pass

Before sending to JD analysis, apply hard filters in this order:

**🚫 HARD SKIP — eliminate immediately, do not surface:**
- Title contains "Senior", "Sr.", "Manager", "Director", "Lead", "Principal", "Staff", "VP" when candidate is Entry or Early band — UNLESS the user explicitly said they want to stretch
- Role is in `industries_avoid`
- Role requires visa sponsorship but user needs it (and company doesn't offer it)
- Salary listed is below `salary_min`
- Job was already tracked (check tracking table)
- Deal-breaker match

**⚠️ Flag for review (surface but label clearly):**
- Title is one level above yoe_band (e.g., "Senior Analyst" for an Early-band candidate) — label as "Stretch"
- Location doesn't match but role is fully remote and strong otherwise

**Flag for review if:**
- Salary range is listed and falls below `salary_min`
- Location doesn't match but role seems otherwise strong

---

## Output Format

Present a ranked search results table:

```
🔍 JOB SEARCH RESULTS — [date]
Found [N] matches after filtering [M] raw results
Sources used: [Indeed | Dice | LinkedIn]
───────────────────────────────────────────────────────────────
PRIORITY A (Strong Fit)
# | Company        | Role                  | Location    | Source   | Posted   | URL
1 | Acme Corp      | Senior PM             | Remote      | LinkedIn | 2d ago   | [link]
2 | Beta Inc       | Product Manager II    | SF (hybrid) | Dice     | 1d ago   | [link]

PRIORITY B (Moderate Fit — worth reviewing)
3 | Gamma Co       | Group PM              | NY (onsite) | Indeed   | 3d ago   | [link]

SKIPPED ([N] jobs excluded — [top reason])
───────────────────────────────────────────────────────────────
→ Analyze Priority A jobs? (→ Module 4)
→ Update search filters?
```

Limit to **10 Priority A** jobs displayed per session. If more qualify, note it and offer to expand.

---

## Fit Pre-Scoring

Before full JD analysis (Module 4), do a fast pre-score on each result based on title and snippet alone:

- **Priority A:** Title matches target, seniority looks right, no red flags → score ≥ 70 (estimated)
- **Priority B:** Title is close but not exact, or seniority unclear → score 50–69
- **Skip:** Title is clearly off, or hard filters triggered

Full fit scoring happens in Module 4 after reading the complete JD.

---

## When No MCP Tools Are Available

If no job search connectors are active:
1. Inform the user which connectors would help (Indeed, Dice, LinkedIn — note that LinkedIn requires the linkedin-mcp-server install, see https://github.com/stickerdaniel/linkedin-mcp-server)
2. Offer to search via web_search as a fallback — results will be less structured
3. Accept user-pasted job URLs/descriptions and route directly to Module 4
