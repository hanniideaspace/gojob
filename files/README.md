# gojob — LinkedIn MCP Integration Patch

This bundle updates the **gojob** skill to make use of the optional `linkedin-mcp-server` connector when it's installed and connected. Everything is gracefully optional — if LinkedIn MCP isn't connected, the skill continues to work exactly as before using Indeed/Dice/web search.

## Files in this patch

| File | Purpose |
|------|---------|
| `SKILL.md` | Adds connector awareness, LinkedIn entry points, hygiene rule |
| `modules/03-job-search.md` | Adds LinkedIn as a job source with priority logic and usage limits |
| `modules/04-jd-analysis.md` | Optional company enrichment (size, posts, recent signals) for Priority A jobs |
| `modules/06-application-prep.md` | Optional pre-pass for cover letter hooks and hiring-manager-aware intros |

Modules 1, 2, 5, 7, 8, 9, 10 are unchanged.

## How to apply

1. **Locate your existing gojob skill folder.** If you uploaded it to Claude.ai, you'll need to re-upload the updated version. If you maintain it in a git repo or local folder, replace the four files there.

2. **Replace these four files** with the versions in this bundle, preserving the same paths:
   - `SKILL.md`
   - `modules/03-job-search.md`
   - `modules/04-jd-analysis.md`
   - `modules/06-application-prep.md`

3. **Re-upload / re-publish** the skill in whatever environment it lives in.

4. **Verify** by starting a job-search session and asking something like *"what connectors are available?"* — the skill should now reference LinkedIn as one of the possible sources.

## What changes in behavior

**Before LinkedIn MCP is connected:** zero behavior change. The skill notes LinkedIn as an *available but not connected* connector and uses Indeed/Dice/web search as before.

**Once LinkedIn MCP is connected:**
- Module 3 will use LinkedIn for senior/named-company searches alongside Indeed/Dice
- Module 4 may pull a quick company enrichment for Priority A jobs (recent posts, size, signals)
- Module 6 can ground cover letter hooks in real recent company activity

## Hygiene built into the patch

The updates include explicit guardrails so the skill doesn't burn through your LinkedIn account:

- LinkedIn calls are **opt-in by relevance**, not used by default for every search
- **Total LinkedIn calls per session** kept in single digits
- Enrichment is **gated to Priority A jobs** the user is actively pursuing, never every search result
- **No fabrication rule extended** to company facts — if a "recent post" is referenced, it must come from a real LinkedIn call

## When you're ready

Once your throwaway LinkedIn account is warmed up (a few days of normal browsing) and you've successfully run `uvx linkedin-scraper-mcp --login`, register the server in your Claude Desktop config:

```json
{
  "mcpServers": {
    "linkedin": {
      "command": "uvx",
      "args": ["linkedin-scraper-mcp"]
    }
  }
}
```

Restart Claude Desktop. Open a chat and confirm tools like `search_jobs`, `get_company_profile`, etc. are available. From that point on, the patched gojob skill will use them automatically when relevant.
