# Dear Future ASN ♡
Personal CPNS BPS study diary, static HTML/CSS/JavaScript, no dependencies, API keys, backend, or build step.

## Deploy to Vercel
1. Extract this archive. Upload all files in the folder (including vercel.json) to a new GitHub repository. index.html must be at repository root.
2. Open https://vercel.com/new, import the repository. Choose Framework Preset **Other**, Root Directory `.` (repository root), leave Build Command empty and Output Directory default (or `.` if requested). No install command or environment variables are necessary.
3. Click Deploy. Open the generated HTTPS URL.

Alternative: from the extracted folder, run `npx vercel` then `npx vercel --prod`. This requires Node.js, an internet connection and a Vercel account. Choose no framework, no build, root `.`.

## Local preview
Run `python -m http.server 8000` in the project directory; visit http://localhost:8000. Or use VS Code Live Server. Avoid relying on file:// for notification/storage behavior.

## Features
- Jakarta-time daily dashboard, countdown to user-provided exam windows, adjustable individual exam dates.
- 16 Dec 2026–12 Apr 2027: SKD until actual SKD day or 21 Feb, then SKB. Tue–Fri 18:30–20:30 (one subject); Sat 09:00–11:30 configurable; Sun/Mon rest. On the personal exam date no session; after personal SKB date sessions end.
- Calendar, checklists, daily notes, habits, focus timer, subject progress, streak, score journal and trend graphs.
- Daily rotating original affirmations, Qur'an Arabic excerpts and paraphrased reflections with links to full verses, Prophet Yunus prayer, 36 SKD and 29 SKB topic insights.
- Optional in-page and browser notifications (open site only); .ics calendar file with 15-minute alarm. Import into a dedicated calendar; re-export and replace when exam dates or Saturday time changes.
- localStorage, JSON backup/restore, reset with confirmation. No login, sync, or background push. Use JSON backup when changing browser/device. Checklists are stored per date and phase/type; changing an exam date can change the schedule.
- Saturday tryout is a scheduled session and score log, not a built-in full question bank. Score limits are practice assumptions based on historical SKD format, not claims about the upcoming official rules. SKB logged in percentages. Exam windows and Semarang placement are personal targets, not official confirmation.

## Customize
Edit `data.js` for study content, daily reflections and dates; `styles.css` for appearance; `app.js` for tracker logic. No external assets are required. All date/time schedule calculations use WIB (Asia/Jakarta). Source links appear in Study library. Qur'an text snippets are summaries of meaning rather than official translations.
