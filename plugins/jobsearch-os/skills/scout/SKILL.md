---
name: scout
description: >
  This skill should be used when the user runs "/scout" or says "scout for jobs",
  "check my job alerts", "any good postings today?", "find roles that fit me",
  "review my job alert emails", or when a scheduled task asks for a JobSearch OS scout.
metadata:
  version: "0.6.1"
---

# Scout: surface postings worth a look

Review new job-alert emails, read the postings, score each one against the user's settings, and list only the ones at or above the fit threshold. Read the `jobsearch-os-rules` skill first and load the user's settings.

Scouting only brings postings to the user's attention. Never apply, never add or change rows on the Applications tab, never draft a cover letter, and never contact anyone. The one tracker change `/scout` makes is adding matches to the Scouted tab. The user decides what moves on to `/apply`.

## 1. Window and sources

1. Load the scout log: a Google Doc titled `JobSearch OS Scout Log` in the Drive year folder. If it doesn't exist, create it with a one-line description and an empty "Reviewed postings" list. The log records each posting already reviewed (company, role, link or job ID, score, date) and the time of the last scout.
2. Search window: from the "Last scout" time in the log to now. If there is no last scout, use the last 24 hours. If the user named a window ("scout the last 3 days"), use that.
3. Sources: the "Job alert sources" list in the settings. If the settings have none, use these defaults and say so:
   - Job boards: LinkedIn job alerts (`jobalerts-noreply@linkedin.com`, `jobs-noreply@linkedin.com`), Indeed (`match.indeed.com`), Glassdoor (`noreply@glassdoor.com`), ZipRecruiter, Built In, Wellfound, Dice
   - Staffing and talent platforms: Kforce, Aquent, hackajob
   - Company career alerts: senders on `jobs2web.com`, `myworkday.com` job notifications, `avature.net`, and any careers@ address
   - Any other mail sent to the user's search email or alias that contains a job posting
4. Search Gmail for each source within the window. Search across all of the user's addresses, because some alerts (often LinkedIn) go to a different address than the search alias.

## 2. Pull the postings

1. Read each alert email in full. Many alerts hold several postings; list every one: company, role title, location, salary if shown, and the posting link.
2. Drop postings already in the scout log, already on the Scouted tab (same link, or same company and role), or already on the Applications tab.
3. Drop clear mismatches before opening anything: wrong level (for example internships or associate roles when the user targets director level), a location the settings rule out, or a posted maximum salary below the pay floor.
4. For each remaining posting, open the full job description with web fetch. Company career sites (Greenhouse, Lever, Ashby, most Workday and SmartRecruiters pages) usually load. LinkedIn, Indeed and Glassdoor job pages often block automated reading or need a sign-in. When the page won't load, look for the same role on the company's own careers site. If that fails too, score from the email text and mark the result "JD not reviewed".

## 3. Score

Score each posting from 1 to 10 against the settings and the user's resume:

- Role and level match the target roles and level (up to 3 points)
- Location and remote policy fit the settings (up to 2 points)
- Pay: posted range meets the pay floor, or no range posted (up to 2 points; 0 if the posted maximum is below the floor)
- Experience match: the job's must-haves are backed by the user's resume and "claims I can back" list (up to 3 points). Subtract for must-haves on the "claims I won't make" list.

Be strict. A 7 means the user would likely want to apply. Do not round up to reach the threshold. Use the fit threshold from the settings (default 7).

## 4. Report

List postings at or above the threshold, highest score first. For each one:

- **Score / 10. Company, Role.** Location, salary if known.
- Why it fits, in one line.
- The main gap or risk, in one line.
- The posting link, and "JD not reviewed" if the full description could not be opened.

Then one line: how many postings were reviewed, how many scored below the threshold, and how many couldn't be opened. Offer `/apply` for any match.

If nothing meets the threshold, say so in one line with the counts. Do not list low scorers unless the user asks.

When running as a scheduled task and at least one posting met the threshold, send one push notification if a notification tool is available: one line under 200 characters, for example "Job scout: 3 new matches. Top: 8/10 Acme, Director of Product. See the Scouted tab." Send none when nothing met the threshold.

## 5. Scouted tab

Read the tracker's Scouted tab. If it doesn't exist, follow "Upgrading an older tracker" in `../setup/references/tracker-spec.md`; if the user declines, skip this step and say matches are in the report and the scout log only.

Append one row per posting at or above the threshold: Date Found (today), Company, Role, Score, Why It Fits (one line), Main Gap (one line), Link, Source, JD Reviewed? (Yes or No), Status New, Notes (location and salary if known). Write below the last filled row. Never overwrite or change existing rows; the user may have edited them. Read the tab back and confirm the Dashboard's Scouting block still calculates. Add the number of rows added to the report's closing line.

## 6. Log

Append every reviewed posting (all scores, not just matches) to the scout log, and update "Last scout" to the current time. Read the log back to confirm.
