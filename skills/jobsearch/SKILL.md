---
name: jobsearch
description: "Set up or run JobSearch: use on \"init JobSearch\" to build a job-search Obsidian vault, install job MCP sources, and schedule runs; or on \"run JobSearch\" / \"run now\"."
---

# JobSearch

Three modes, also available as `/jobsearch:init`, `/jobsearch:run`, and `/jobsearch:tune`. `init JobSearch [dir]` sets everything up. `run JobSearch` (or "run now") does one search pass. `tune JobSearch` turns the user's reactions to past results into search changes. Everything the pipeline needs lives as notes in a `JobSearch/` folder, so a scheduled headless run needs only that folder and this skill.

## Vault conventions (follow in every note this skill writes)
- One top-level folder, `JobSearch/`, with a hub note of the same name: `JobSearch/JobSearch.md`. Run notes sit directly in `JobSearch/`, one per run, named `Run <N> of <Weekday>, <D> <Month>, <YYYY>`. Run notes follow the run template exactly (see Run note format) and are exempt from the frontmatter and Connections conventions below.
- Frontmatter on every note: `tags` as a list of `type/<kind>` and `topic/<subject>` tags, and `created: YYYY-MM-DD`. Add other fields only where useful (for postings, see the format below).
- Body: `# <Note title>`, then a one or two sentence summary, then `##` sections written in plain full sentences.
- Every note ends with `---` and a `## Connections` section: one bullet per wikilink, `- [[Note]]: why it is related`, and a final bullet linking its parent hub.
- Note file names are Title Case with spaces, no slugs.
- No emojis.
- If the target vault already exists, list its folders and tags and read two or three hub notes first. If it uses different conventions (tag prefixes, hub notes, a Connections section, date fields), match the vault's conventions instead of these defaults and tell the user what you matched.

## Mode 1: init

### 1. Ask the user (one message, wait for answers)
- Vault path (absolute; create it if missing; an existing vault is fine, everything goes in `JobSearch/`)
- Target roles/titles (list)
- Locations, and remote preference (remote / hybrid / onsite / any)
- Seniority (e.g. intern, entry, mid, senior, staff, manager)
- Must-have companies (optional; names or career-page URLs)
- Exclusions (companies, keywords; optional)
- Minimum salary (optional)
- Which sources to enable: LinkedIn, Glassdoor, Indeed, company career pages (default all)
- Resume (optional): a file path (PDF, DOCX, MD, or TXT), pasted text, or "skip". If they skip, continue without it; say they can add `JobSearch/Resume.md` later.

Default schedule is every 6 hours; mention it and accept a change.

### 1b. Options rundown (wait for confirmation)
If a resume was given, read it and extract: current and past titles, years of experience, skills and tools, domains/industries, education, certifications, and location. Then combine it with the answers and present one rundown the user can edit:
- **Target titles:** the ones they gave, plus adjacent titles their background fits (mark which are suggestions).
- **Seniority band:** what they asked for, and what the resume suggests if different, with one line of reasoning.
- **Locations and remote:** as given; note relocation or remote-only implications.
- **Search keywords:** must-include skills and keywords to exclude.
- **Companies:** their must-haves, plus 5 to 10 suggested companies that match their domain and level (marked as suggestions).
- **Salary:** their floor, or a typical range for the role, level, and location if they gave none (labeled an estimate).
- **Sources:** which are enabled, and what each needs (API key, sign-in, or nothing).
- **Scoring:** each posting gets an N/10 score with a one-line reason; with a resume the score weighs resume fit, without one it uses the answers only.
Without a resume, give the same rundown from their answers alone and skip the resume-only suggestions. Ask them to accept, remove, or add items; write only confirmed items to `Profile.md`.

### 2. Check prerequisites
Run `claude --version`, `uv --version`, `node --version`. If `uv` is missing and LinkedIn is enabled, install it (`curl -LsSf https://astral.sh/uv/install.sh | sh` on macOS/Linux, `powershell -c "irm https://astral.sh/uv/install.ps1 | iex"` on Windows) after telling the user.

### 3. Set up sources (user scope so scheduled runs see them)
- LinkedIn: bundled with this plugin (`linkedin` server declared in the plugin's `plugin.json`, from stickerdaniel/linkedin-mcp-server via `uvx`), so it is already installed. Tell the user to run `uvx mcp-server-linkedin@latest --login` once to sign in. Warn: it uses their real LinkedIn account; keep volume low. If they do not want LinkedIn, disable it in `Configuration.md`.
- Glassdoor (HasData/glassdoor-mcp): ask for a HasData API key (free at hasdata.com, about 100 calls/month on free tier). Then:
  `claude mcp add --scope user --transport http glassdoor "https://mcp.hasdata.com/api/mcp?apis=glassdoor" --header "x-api-key: <KEY>"`
  Never write the key into the vault. If they skip it, disable Glassdoor.
- Indeed (docs.indeed.com/mcp): cannot be installed from the CLI. Tell the user: in claude.ai, Settings > Connectors (or Search and tools > Add connectors), add Indeed and sign in. Claude Code signed in with the same claude.ai account can use it. Runs skip Indeed if its tools are absent.
- Company career pages: nothing to install; fetched with WebFetch from public ATS feeds.

If a step fails, record it in `Configuration.md` under "Source status" and continue.

### 4. Write the vault
Create under `<vault>/JobSearch/`, following the conventions above:

- `JobSearch.md` (tags `type/hub`, `topic/jobs`, `topic/home`): one-paragraph summary of the user's search, a `## How runs work` section copying "Run instructions" below, a `## Runs` section listing run notes newest first (each run adds itself at the top), and Connections to every note listed here.
- `Profile.md` (`type/reference`, `topic/profile`): confirmed rundown items: roles, locations, remote, seniority, salary floor, keywords, exclusions.
- `Resume.md` (`type/reference`, `topic/resume`; only if given): the resume converted to clean markdown, plus a `## Skills summary` section. It stays local; use it only as matching context within runs.
- `Companies.md` (`type/reference`, `topic/companies`): one bullet per company: `- Name | careers URL | ats: greenhouse|lever|ashby|other | board token`. Resolve the ATS by fetching the careers page and looking for `boards.greenhouse.io/<token>`, `jobs.lever.co/<token>`, or `jobs.ashbyhq.com/<token>`.
- `Sources.md` (`type/reference`, `topic/sources`): each source, how it is queried, what it needs, and the LinkedIn and Glassdoor volume warnings.
- `Configuration.md` (`type/reference`, `topic/configuration`): `interval_hours: 6`, enabled sources, per-run caps (`glassdoor_max_calls: 1`, `linkedin_max_searches: 3`, `indeed_max_searches: 5`), `min_score: 5` (out of 10), and a "Source status" section.
- `Preferences.md` (`type/reference`, `topic/preferences`): starts empty except a `## How to give feedback` section explaining the three ways below; `## Learned preferences` (rules runs must follow), `## Pending suggestions`, and `## Tuning history` (dated changes) fill in over time.
- `Run N of DayOfWeek, Day Month, Year.md`: the run template (see Run note format), unless it already exists.
- `.jobsearch/feedback.tsv`: header `run_note\tjob_title\tcompany\tstate\tnotes\tprocessed`.
- `.jobsearch/seen.tsv`: header `key\tfirst_seen\trun_note`.
- `.claude/settings.json` allowing headless runs:
```json
{"permissions":{"allow":["Read","Write","Edit","Glob","Grep","WebFetch","mcp__glassdoor","mcp__plugin_jobsearch_linkedin","mcp__claude_ai_Indeed"],"deny":["mcp__plugin_jobsearch_linkedin__send_message","mcp__plugin_jobsearch_linkedin__connect_with_person"]}}
```
After install, run `claude mcp list` and correct the server prefixes above to the actual names.

### 5. Schedule (every interval_hours, default 6)
Command: `cd "<vault>/JobSearch" && "<path from command -v claude>" -p "run JobSearch" >> .jobsearch/run.log 2>&1`
- Linux: add to crontab: `0 */6 * * * <command>`.
- macOS: write `~/Library/LaunchAgents/com.jobsearch.run.plist` with `StartInterval` 21600, `ProgramArguments` [`/bin/zsh`,`-lc`,`<command>`], then `launchctl load` it.
- Windows: `schtasks /create /tn JobSearch /sc hourly /mo 6 /tr "cmd /c <command>"`.
Show the user what was registered and how to remove it.

### 6. Finish
Do one run now (Mode 2), then report: notes created, sources working, sources needing user action, next scheduled run.

## Mode 2: run

### Run instructions
1. Find the `JobSearch/` folder (current directory, or ask). Read `Profile.md`, `Companies.md`, `Configuration.md`, `Preferences.md`, `.jobsearch/seen.tsv`, `.jobsearch/feedback.tsv`, and `Resume.md` if it exists. Then, before any scraping, read every earlier run note and collect each job's checkbox state (`- [x] Applied`, `- [x] Did not apply`, or neither) and anything written after `Notes:`. Compare against `feedback.tsv` (header `run_note\tjob_title\tcompany\tstate\tnotes\tprocessed`) to find what is new or changed, record it there, and do a quick tune (Mode 3, steps 2 and 3). Apply clear-cut changes automatically (for example a company, keyword, location, or seniority the notes explicitly reject), and add the rest to `Preferences.md` under `## Pending suggestions` for the user to review with `tune JobSearch`. Never edit the user's checkboxes or notes.
2. Query each enabled source, respecting caps:
   - Company pages: Greenhouse `https://boards-api.greenhouse.io/v1/boards/<token>/jobs?content=true`, Lever `https://api.lever.co/v0/postings/<token>?mode=json`, Ashby `https://api.ashbyhq.com/posting-api/job-board/<token>`. Other: fetch the careers page.
   - LinkedIn: `search_jobs` per role and location, then `get_job_details` for new IDs.
   - Glassdoor: `getJobListings` with `sort: recent`; details only for strong matches.
   - Indeed: Job Search, then Job Detail for new IDs.
3. Keep postings matching the profile (role, location/remote, seniority, exclusions, salary if stated) and the rules in `## Learned preferences`. Use recent Applied jobs as positive examples, and Did not apply jobs (weighted by their notes) as negative examples when judging fit. Score each kept posting N/10 (against `Resume.md` too if it exists) and drop those below `min_score`. Dedupe key: `source:id`, plus `company|normalized title|location` to catch cross-posts.
4. Write all new postings from this run into one run note in `JobSearch/`, using the user's local time:
   - Name: `Run <N> of <Weekday>, <D> <Month>, <YYYY>.md`, e.g. `Run 2 of Friday, 27 November, 2026.md`. `<N>` is 1 plus the number of existing run notes for that date. Write the day without a leading zero and the month in full.
   - Write a run note even when there are no new postings, so every run is visible; it then contains only the line `No new postings this run.`
   - Order jobs by score, highest first. Append each posting's key to `seen.tsv` with the run note name, and add a link to the run note at the top of `## Runs` in `JobSearch.md`.
5. If a source fails, note it in `.jobsearch/run.log` and the "Source status" section of `Configuration.md`; never stop the whole run.
6. Never apply, message, or connect on anyone's behalf.

### Run note format
If `JobSearch/Run N of DayOfWeek, Day Month, Year.md` exists, it is the user's template: follow its exact structure, replacing the placeholders, and repeat the job block once per posting. Never modify or delete the template itself, and don't count it as a run. Init creates it with this default if missing:
```markdown
# <Job title>
### <Company>
#### <Location> (<Remote, Hybrid, or Onsite>)
### Insights
<N>/10. <Why this job is being recommended: fit with the profile, resume, and past Applied choices, plus any gaps.>
**Link to original job posting:** <url>
- [ ] Applied
- [ ] Did not apply
Notes: 

---
```
The user ticks Applied or Did not apply and can write anything after `Notes:` (e.g. "too senior", "great team, wrong city"). Both are read before the next scrape.

## Mode 3: tune

Use on "tune JobSearch", "tune my results", or when the user says what they liked or disliked about results in chat.

### How users give feedback (explain these in Preferences.md)
1. Tick `Applied` or `Did not apply` under a job in any run note. Applied is a strong positive signal; Did not apply is a negative signal, explained by the notes if any. Neither ticked means not reviewed yet, which is no signal.
2. Write anything after `Notes:` under a job (e.g. "fewer fintech, more remote", "salary too low").
3. Tell Claude directly: "tune JobSearch: I want less X and more Y".

### Steps
1. Collect feedback since the last entry in `## Tuning history`: checkbox states and `Notes:` text from run notes (via `feedback.tsv`), `## Pending suggestions` in `Preferences.md`, and anything the user just said.
2. Find patterns across likes and dislikes: titles, seniority, companies, industries, skills, locations, remote, salary, and source. Note which sources produce the most likes.
3. Draft changes, each with its evidence (e.g. "Exclude crypto companies: 4 of 4 crypto postings disliked"):
   - add or drop target titles, keywords, or exclusions in `Profile.md`
   - add companies the user liked to `Companies.md`
   - adjust seniority, salary floor, or `min_score`, or per-source caps in `Configuration.md`
   - new plain-language rules for `## Learned preferences`
4. Show the list and ask the user to accept, edit, or reject each item (in a scheduled run, skip this and only write clear-cut changes, per Mode 2 step 1).
5. Apply accepted changes, add a dated entry to `## Tuning history` listing what changed and why, clear handled items from `## Pending suggestions`, and set `processed` in `feedback.tsv`.
6. Never edit checkboxes or notes in run notes; they belong to the user.

