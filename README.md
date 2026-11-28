# JobSearch for Claude Code

A Claude Code plugin that builds a `JobSearch/` folder in your Obsidian vault and fills it every 6 hours with new postings from LinkedIn, Glassdoor, Indeed, and company career pages. Each run is one note, named like `Run 2 of Friday, 27 November, 2026`.

## Install
In Claude Code:
```
/plugin marketplace add apandey02/claude-jobsearch
/plugin install jobsearch@claude-jobsearch
```
Then run `/jobsearch:init` (or say "init JobSearch"). Update later with `/plugin marketplace update claude-jobsearch`.

## Commands
- `/jobsearch:init [vault path]`: asks for your vault, target roles, locations, seniority, companies, and optional resume; shows a rundown of options to confirm; connects sources; schedules runs every 6 hours.
- `/jobsearch:run`: scrape now.
- `/jobsearch:tune`: review suggested changes based on your feedback.

## Tuning results
Under each job in a run note, tick `Applied` or `Did not apply` and write anything after `Notes:`. The next run reads these before scraping, applies clear-cut changes on its own, and lists the rest in `Preferences.md` for `/jobsearch:tune`.

## What you need
- Claude Code, and `uv` (installed for you if missing) for LinkedIn
- A LinkedIn account (one-time browser login; keep volume low)
- A free HasData API key for Glassdoor (about 100 calls/month free)
- An Indeed account, added as a connector in claude.ai (cannot be installed from the CLI)

## Sources
- LinkedIn: https://github.com/stickerdaniel/linkedin-mcp-server (bundled)
- Glassdoor: https://github.com/HasData/glassdoor-mcp
- Indeed: https://docs.indeed.com/mcp
- Company pages: public Greenhouse, Lever, and Ashby job feeds
