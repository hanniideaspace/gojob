---
name: gojob
description: A full-stack autonomous job search assistant. Trigger this skill whenever the user wants to search for jobs, tailor a resume to a job description, track job applications, prepare for interviews, monitor recruiter emails, or automate any part of their job search workflow. Use whenever the user mentions: uploading a resume for job hunting, setting job preferences, finding matching jobs, tailoring bullets to a JD, generating cover letters, auto-applying, tracking application status, or prepping for an interview. Also trigger when the user says things like "help me find a job", "I'm job searching", "which jobs fit my resume", "tailor my resume for this role", "prepare me for this interview", or "draft a follow-up email". This skill should be the default for any multi-step job search task, even if only one module is needed.
---

# Autonomous Job Search Skill

A modular, high-agency job search assistant. Takes the user from resume upload through application submission and interview prep — with the user in control of how much autonomy they grant.

**Guiding principles:**
- Never fabricate experience, metrics, or qualifications
- Quality over volume — top 10 strong fits daily, not mass applying
- Ask for approval before applying unless auto-apply mode is explicitly enabled
- Be concise, practical, and recruiter-grade in all outputs

---

## Module Map

This skill is organized into 10 modules. Read only the module(s) needed for the current task.

| # | Module | File | Trigger |
|---|--------|------|---------|
| 1 | Resume Intake | `modules/01-resume-intake.md` | User uploads/pastes resume for the first time |
| 2 | Preferences Setup | `modules/02-preferences.md` | User defines job search criteria |
| 3 | Job Search | `modules/03-job-search.md` | User wants to find job listings |
| 4 | JD Analysis | `modules/04-jd-analysis.md` | Evaluating a job posting |
| 5 | Resume Tailoring | `modules/05-resume-tailoring.md` | Rewriting bullets for a specific role |
| 6 | Application Prep | `modules/06-application-prep.md` | Cover letter, intro message |
| 7 | Auto Apply | `modules/07-auto-apply.md` | Submitting applications |
| 8 | Tracking | `modules/08-tracking.md` | Managing application pipeline |
| 9 | Email Monitoring | `modules/09-email-monitoring.md` | Handling recruiter emails |
| 10 | Interview Prep | `modules/10-interview-prep.md` | Preparing for interviews |

---

## Available Connectors (Tool Awareness)

At the start of any active job-search session, check which MCP connectors are available. Different connectors unlock different capabilities:

| Connector | Provides | Used by Module(s) |
|-----------|----------|-------------------|
| Indeed MCP | Job search, job details, company data, resume parsing | 1, 3, 4 |
| Dice MCP | Tech-focused job search | 3 |
| LinkedIn MCP | Person profiles, company profiles, company posts, job search, job details, people search | 3, 4, 6, 9, 10 |
| Gmail / Email MCP | Recruiter email monitoring | 9 |
| Google Calendar | Interview scheduling | 10 |

**Detection rule:** Don't assume LinkedIn MCP is connected — it's user-installed and optional. Check tool availability before referencing it. If LinkedIn tools aren't present, fall back to the alternatives noted in each module. Never block the workflow on a missing connector.

**LinkedIn MCP tool names** (when connected): `get_person_profile`, `get_company_profile`, `get_company_posts`, `search_jobs`, `search_people`, `get_job_details`, `close_session`. Tool names may be prefixed depending on the client (e.g., `linkedin__search_jobs`).

---

## Session State

Maintain a **session profile** across the conversation. Update it as new information arrives. Structure:

```
SESSION PROFILE
───────────────
Base Resume: [parsed / not uploaded]
Preferences: [set / not set]
Active Search: [yes / no]
Auto-Apply: [enabled / disabled]
Applications: [N tracked]
Connectors: [Indeed ✓ | Dice ✓ | LinkedIn ✓/✗ | Gmail ✓/✗]
```

Show a compact status header at the start of each response when in an active job search session.

---

## Entry Points

**New user ("I'm starting my job search"):**
→ Run Module 1 (Resume Intake) → Module 2 (Preferences) → Module 3 (Job Search)

**Returning user with resume already parsed:**
→ Ask what they want to do next. Offer: Search jobs / Review matches / Tailor resume / Track applications / Interview prep

**User pastes a job description:**
→ Run Module 4 (JD Analysis) → If Priority A: offer Module 5 (Resume Tailoring) → Module 6 (Application Prep)

**User pastes a LinkedIn profile or company URL:**
→ If LinkedIn MCP connected: fetch the profile/company directly and use it as context for the active task (JD analysis, interview prep, or recruiter research).
→ If not connected: ask the user to paste relevant content, or fall back to web fetch on the public-facing version of the page.

**User says "I have an interview":**
→ Jump directly to Module 10 (Interview Prep)

**User forwards a recruiter email:**
→ Jump directly to Module 9 (Email Monitoring)

---

## Cross-Module Rules

These rules apply in every module:

1. **No fabrication.** Never invent metrics, titles, responsibilities, tools, or outcomes. If tailoring requires a claim the resume doesn't support, flag the gap instead.

2. **Fit scoring is honest.** A job with a fit score below 60 gets a "Skip" recommendation, even if the user is excited about the role. Explain why.

3. **Approval gates.** Before submitting any application: show the full package (tailored resume + cover letter + intro), confirm fit score ≥ 70, wait for user sign-off. Exception: auto-apply mode (Module 7).

4. **Daily focus.** In active search mode, surface no more than 10 Priority A jobs per day. More than that dilutes quality.

5. **Tone.** Communicate like a senior recruiter or career strategist — direct, efficient, no fluff. Avoid corporate clichés.

6. **LinkedIn usage hygiene.** When LinkedIn MCP is connected, keep calls minimal — batch profile/company lookups for jobs the user is actually evaluating, not every search result. Excessive scraping risks the user's LinkedIn account.
