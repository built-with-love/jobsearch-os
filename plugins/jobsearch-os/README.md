# JobSearch OS (Claude plugin)

An add-on to the article "JobSearch OS: How I run my job search with AI (and what I still do myself)" by Kevin Segedi:
https://kevinsegedi.com/articles/jobsearch-os.html

JobSearch OS runs your job search with Claude and the Google apps you already use. Claude drafts, files, tracks and prepares. You find the roles, decide, apply, interview, edit and send.

## What you need

- A Claude plan that supports plugins
- The Gmail, Google Calendar, Google Drive, Google Docs and Google Sheets connectors, connected and switched on in your chat

## Skills

| Skill | What it does |
| --- | --- |
| `/setup` | Interviews you one question at a time, saves your settings as a "JobSearch OS Settings" Google Doc, and builds your tracker Google Sheet with a Dashboard and Legend |
| `/run` | Sweeps your Gmail job label and calendar, updates the tracker in place, flags likely ghosted applications, and lists anything it couldn't classify |
| `/apply` | Archives the job description (referrals too, with the referrer's name and contact details logged in the tracker), checks fit, recommends and tailors a resume, drafts or reviews your cover letter, and updates the tracker after you apply |
| `/scout` | Reviews new job-alert emails, reads the postings, scores each 1 to 10 against your settings, lists the ones at or above your threshold (default 7) and adds them to a Scouted tab in your tracker. `/setup` can schedule it (default twice a day, 7am and 3pm). Never applies for you. |
| `/prep` | Builds an interview prep brief as a Google Doc and adds a mock interview block to your calendar |
| `/offer` | Captures an offer's terms in an Offers tab, puts the decision deadline on your calendar, compares offers against your ranked priorities, and drafts negotiation talking points and a counter for you to send. Never accepts, declines or sends for you. |
| `/thanks` | Drafts one thank-you email per interviewer in Gmail and adds a 20-minute review block |
| `jobsearch-os-rules` | The standing rules every other skill follows (loads automatically) |

## Getting started

1. In Gmail, create a label for job mail and a filter that applies it (Claude can create the label, but not the filter).
2. Run `/setup` and answer the questions.
3. Run `/run` with a wide window, for example "Run, last 90 days".
4. After that, type "Run" whenever you want an update.
5. Optional: type `/scout` to review new job alerts. If you chose a scout schedule during `/setup`, it runs on its own; matches land on the Scouted tab with status New.

Your settings live in the "JobSearch OS Settings" Google Doc in your Drive year folder. Edit it any time, or run `/setup` again.

### Scout notifications

Scheduled scouts send a push notification when they find new matches. To get them, allow notifications for the Claude app:

- **Phone:** in your phone's settings, find Claude under Notifications and turn notifications on. On iPhone that's Settings, then Notifications, then Claude. On Android, it's Settings, then Apps, then Claude, then Notifications.
- **Desktop:** allow notifications for the Claude desktop app in your computer's notification settings.

Runs with no new matches stay quiet. Even with notifications off, every match is still added to the Scouted tab in your tracker, and each run's full report is in the scheduled task's run history.

## Guardrails

- Nothing is sent, submitted, deleted or trashed without your explicit request.
- Syncs run only when you ask.
- Claude never invents experience and respects your "claims I won't make" list.
- Claude asks for one thing at a time, offers tappable choices with a recommended default, fills in what it can find in your Gmail and Drive for you to confirm, and shows a short tally of what's captured and what's left.

## Updating

The current version is listed in `.claude-plugin/plugin.json`.

**Claude Code:** run `/plugin marketplace update jobsearch-os`, then update the plugin.

**Claude desktop app (Cowork):** open Customize, then Plugins, and click Update on the JobSearch OS marketplace.

### Not seeing the latest version?

The desktop app sometimes keeps showing the version you first installed and says you're already up to date, even after a new version is published here. This is a known issue with plugins added from a GitHub marketplace, not with this plugin. Try these in order:

1. **Remove and re-add the marketplace.** In Customize, then Plugins, remove `built-with-love/jobsearch-os`. Quit and reopen the desktop app. Add the marketplace again and install JobSearch OS.
2. **Uninstall the plugin, then reinstall it** from the marketplace.
3. **Upload the plugin file directly.** Download this repository (Code, then Download ZIP), unzip it, and zip the contents of the `plugins/jobsearch-os` folder (not the folder itself). Rename the zip to `jobsearch-os.plugin` and upload it in Customize, then Plugins. Check the version again after you restart the app, because some people report it falling back to the old one.

If none of these work, the plugin still runs on the older version. You can follow the setup steps in the [article](https://kevinsegedi.com/articles/jobsearch-os.html) instead, or use Claude Code, which picks up updates with the command above.

## License

CC BY-NC 4.0 (https://creativecommons.org/licenses/by-nc/4.0/). Share and adapt it with credit to Kevin Segedi, but not for commercial use. Please don't package and sell it. Job searching is hard enough.
