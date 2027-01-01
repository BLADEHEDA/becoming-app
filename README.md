# Becoming: Be. Do. Have.

A daily habit and identity tracker built on the **Becoming** blueprint by Nkwetakem Tabo Bruno.

Tick your six daily habits, follow each day's Becoming theme, watch your weekly progress bar fill, and review past weeks. Works on phone and desktop, installs to the home screen, and opens offline.

## Features

- **Building tab:** Volume III, the dream and the master plan: goal card, dream life and family, then Parts 01–10 (skills, where I am now, business decisions, Plan A, the December launch calendar, the ad message, Plan B with its gates and savings target, the rules, the tracker, open decisions) and the AI brief as an appendix.
- **Today pulls the plan into the day:** each habit shows only what to do today. Affirmations: the goal card. Create: one specific writing or shooting task (from `DAY_PLAN`, otherwise the default for a shoot or copy day). Sell: today's launch steps by group, any dated plan task, the Sunday review and the month review. The launch calendar builds itself: December follows the brochure, later months spread their launch count (`LAUNCHES_PER_MONTH`: 12 in January, 15 from February) evenly and keep rotating Groups A, B and C. Add dated tasks to `DAY_PLAN` in index.html.
- **Today's selection:** on each day, every scheduled Becoming section recommends two of its channels (not videos), shown on the Today tab and highlighted in the section on the Becoming tab. Each section rotates through its whole list in order, two at a time, one step each time it comes up on the schedule, whether or not you watched; no channel repeats until the rest have had a turn. The selection is worked out from the date, so it stays the same all day and on every device, and new channels join the rotation automatically. Series follows one rule: nothing until January 2027; from then on, one series at a time (the first in the Series list) until it is finished and removed. Films have been taken off the list. On Art days it also names two of the three music genres (classical, jazz, blues), rotating the same way.
- **Vision board:** every time you open the app (or come back after 10 minutes away), your vision board opens first, full screen: money, business, freedom and the man you are becoming, in pictures with short first-person captions. Tap *I'm ready · Go to today* (or ×) to close it and land on Today. If your goals are set to pop up, they show after the board closes. The board also has its own *Vision* tab. Photos come from Wikimedia Commons (CC licences) and need internet.
- **Goals:** a Goals button at the top opens your goals: at most two for the month and two for the week. Tap Edit to write them, then Save. Turn on *Show my goals every time I open the app* and they pop up whenever you open the app, with only a Close button (also after it has been in the background for 10 minutes); only the goals you wrote are shown (after the vision board closes). Tick a goal when you hit it. Goals sync with your weeks.
- **Today tab (opens first):** only today's habits in time order, today's progress bar, a link to the full week; ticks sync both ways with the Week grid. The day's habits in time order, big tick buttons, "Up next", today's Becoming theme and a box for your pick
- **The week:** habits × days grid, score per habit, today's column highlighted
- **Weekly progress bar:** targets add up to 40 ticks; hitting every target is 100%, extra ticks count as bonus
- **Clear week** with confirmation and undo
- **Past weeks** with their score; a fresh week starts every Monday
- **Sounds:** click on tick, chime when the day is complete, celebration at 100% (can be switched off)
- **Key wins** and **one strategy** notes for each week
- **Becoming tab:** the full Becoming brochure inside the app (12 sections, A–L; sources by format, action steps, the rules), with a letter bar to jump straight to any section
- **Doing tab:** Volume II as a practice floor, not a reading list. Seven skills, in launch order: **Master** (go deep: one daily drill, one weekly drill) 01 Content Creation, 02 Copywriting (Email Marketing), 03 Public Speaking, 04 Sales Closing; **Sharpen** (keep sharp by using them) 05 Offer Creation (Product Development), 06 Funnel Building, 07 Media Buying. Each skill has its drills, a number to track and practice material; then the swipe vault, numbers, feedback loop, market and Seller's Code. Psychology runs through all seven. On Today, Create carries content (one studio day: Saturday, with a script-prep reminder on Friday) or copywriting (the other days), and Sell carries sales closing (Mon, Tue, Wed, Fri, Sat) or public speaking: a presentation on Thursday (5–8 slides on the TV, modelled on Alex Hormozi) and a keynote on Sunday (no slides; Obama, Malcolm X, Vusi Thembekwayo, Olakunle Soriyan and John Obidi in rotation). Each speaking day gives a topic from Bruno's own field with an audience, like a real booking. Each day shows the skill, today's resource (a TikTok source, a classic ad, a speaker, or a closing tool) and the exact drill. Each skill steps through its drills and resources every time it comes up, so the weeks don't repeat exactly. Building's skill list shows the same seven.
- **Theme links:** tap a section on today's Becoming theme to open it in the Blueprint

## Daily schedule

No clock times: do the habits in this order, whenever your day starts. Each habit shows two jobs, one for today and one for tomorrow.

| Order | Habit | Target |
|-------|-------|--------|
| 1 | Affirmations | 7/7 |
| 2 | Bible Study | 7/7 |
| 3 | Read Book | 6/7 |
| 4 | Create (shoot Mon · Wed · Sat, copywriting other days) | 7/7 |
| 5 | Sell | 7/7 |
| 6 | Becoming | 6/7 |
| All day | Abstain | 7/7 |

## Becoming themes

Mon People & Lives · Tue Design & World · Wed The Frontier · Thu History & Money · Fri Art & Culture · Sat Series · Sun Speech & Presence

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app |
| `fonts/` | Headline fonts, bundled for offline use |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Home-screen install and icons |
| `sw.js` | Offline support; always loads the latest version when online |

## Hosting

Static site, no build step. On Netlify: import this repository, leave the build command empty and the publish directory as the root. Every commit to `main` republishes the site.

## Data and sync

Progress is saved on each device first, so the app works offline. Sign in on the Today tab with your email (a sign-in link is sent by Supabase) and your weeks sync across phone and laptop: every change is uploaded, and the app pulls the latest data when it opens or comes back into view. The database (Supabase project `becoming-app`) only lets each account read and write its own rows.

© 2026 Nkwetakem Tabo Bruno. All rights reserved.

## Reports

The Week tab has a Reports card. Choose **One month** for the full one-page report: consistency, days you showed up, perfect days and streaks, each habit against its target, a day-by-day calendar, month and weekly goals, the abstain record, each week's score with your wins and strategy, and what you studied in Becoming. Choose **Several months** (from / to) or **All time** for the overview: consistency, month by month, habit by habit, month goals, the abstain record, and every week's wins and strategy. Reports download as a PDF (A4). During the first week of each month, Today shows a banner to download last month's report.

### Start fresh

Under the report, **Delete all data** wipes every tick, note, goal and win after you type DELETE. When you're logged in, it also deletes your rows in Supabase and leaves a reset marker, so your other devices clear themselves on their next sync instead of uploading the old data again. If Supabase refuses the delete, the app shows the one-line SQL policy to add.

## Today's selection: YouTube only

Becoming sessions are watched on YouTube, so Today's selection never shows websites. Every chip opens a YouTube search; podcasts, institutions and (for Biographies) books are searched on YouTube too. The full source lists, websites included, stay in the Becoming tab and the brochure.

## Aiming

The Aiming tab holds this year's one goal, and Becoming, Doing and Building all point at it. For 2027: relocate to a first-world country (option 1: Canada), the why behind it, the main target (earn 12,000,000 FCFA in the year: 7M relocation fund, 2.4M living, 0.8M documents and processing, 1.8M buffer), three objectives (grow Solidity Zone, a stable third stream of income, apply for Canada), and an editable Steps checklist. You can tick, edit, reorder, add and delete steps; they sync across devices (stored as the `_aim` row) and Start fresh keeps them. Change the goal each year in `buildAiming()`.
