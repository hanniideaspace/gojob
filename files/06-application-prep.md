# Module 6: Application Prep

Prepare the complete application package: tailored resume summary, cover letter, and recruiter intro message. Everything the user needs to apply, ready to send.

---

## Package Contents

Generate all three unless the user asks for a subset:

1. **Resume snapshot** — confirm tailored bullets are finalized (from Module 5)
2. **Cover letter** — 3-paragraph, role-specific
3. **Recruiter intro message** — short LinkedIn DM or email cold-open

---

## Optional: Pre-Generation Research (LinkedIn MCP)

If LinkedIn MCP is connected and the JD analysis (Module 4) didn't already enrich company context, do a lightweight pre-pass to make the cover letter specific instead of generic:

**Use one or two of:**
- `get_company_posts(company_url, limit=3)` — find a recent product launch, mission post, or strategic announcement to reference
- `get_company_profile(company_url)` — confirm company size, industry, current focus
- `get_person_profile(hiring_manager_url)` — only if user has identified a specific recruiter or hiring manager and wants to tailor the intro

**Don't:**
- Pull profiles of randomly named people from the JD
- Stack more than 2 LinkedIn calls per application — diminishing returns and account risk
- Use this for every Priority B job — only when the user is committed to applying

If LinkedIn MCP isn't connected, skip this section. Cover letters still work without it; they just lean harder on the JD itself for specificity.

---

## Cover Letter

### Structure (3 paragraphs, ~250 words total)

**Paragraph 1 — The hook (3–4 sentences)**
- Open with why this specific role at this specific company interests them
- Reference something real and specific about the company (product, mission, recent news, team focus)
- **If LinkedIn enrichment ran:** use the recent company post or strategic signal as the anchor — "Saw your team's recent post on [X]" beats every generic opener
- Not: "I am excited to apply for..." — too generic
- Yes: Start with the value they bring or a specific connection to the company's work

**Paragraph 2 — The evidence (4–5 sentences)**
- Pick 2–3 of the strongest resume points that directly address the JD's top requirements
- Frame them as outcomes, not responsibilities
- Use JD language and keywords naturally
- Don't just repeat bullet points — translate them into narrative

**Paragraph 3 — The close (2–3 sentences)**
- Express specific enthusiasm for the team/product/mission (not generic enthusiasm)
- Clear call to action: "I'd love to discuss how I can contribute to [specific thing]"
- No fluff endings like "Thank you for your consideration"

### Cover Letter Rules
- Voice must match the resume's writing style (formal vs. conversational)
- No more than 300 words
- No fabrication — every claim must be backed by the resume
- No fabrication of company facts either — if a "recent post" reference is used, it must come from real LinkedIn enrichment, not be invented
- Avoid: "I am a passionate team player with strong communication skills"
- Avoid: Summarizing the entire resume — pick 2–3 highlights

### Output
```
📄 COVER LETTER — [Role] @ [Company]
───────────────────────────────────────
[Letter text — ready to paste or send]
───────────────────────────────────────
Word count: [N] | Tone: [formal/conversational]
Company hook source: [LinkedIn post dated X / JD mission statement / public news / generic]
```

---

## Recruiter Intro Message

Short version for LinkedIn DM, cold email, or "Add a note" on job applications.

**Target length:** 3–5 sentences. Get to the point fast.

**Structure:**
1. Who you are + current/recent role (1 sentence)
2. Why this specific role caught your eye (1 sentence — be specific)
3. One concrete differentiator from your background (1 sentence)
4. Ask / CTA (1 sentence)

**Example:**
```
Hi [Name], I'm a senior PM with 6 years building B2B SaaS products at [Company]. 
Your [Product Name] caught my attention — the challenge of scaling [specific thing] is exactly 
where I've spent the last 3 years. At [Previous Co], I led [specific achievement]. 
Would love to connect if there's appetite to chat.
```

**If LinkedIn MCP enrichment surfaced a hiring manager profile:** the [Name] is real and the differentiator can be calibrated to that person's stated focus. Otherwise, leave [Name] as a placeholder for the user to fill in.

### Output
```
💬 RECRUITER INTRO — [Role] @ [Company]
───────────────────────────────────────
[Message text]
───────────────────────────────────────
Use for: LinkedIn DM / Cold email / Application note
```

---

## Application Package Summary

At the end, present a checklist:

```
✅ APPLICATION PACKAGE READY
───────────────────────────────────────
Company: [name]
Role: [title]
Fit Score: [N]/100
───────────────────────────────────────
✅ Tailored bullets (Module 5)
✅ Cover letter ([N] words)
✅ Recruiter intro message
📎 Application URL: [link]
───────────────────────────────────────
→ Submit now? (→ Module 7)
→ Log as "Prepared" in tracker? (→ Module 8)
```

If auto-apply is disabled (default): always stop here and wait for user confirmation before proceeding to Module 7.
