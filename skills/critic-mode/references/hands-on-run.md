# Lane A: the hands-on run (and lane F: automated scans)

## Set up a safe copy
- Export the exact version under review into a new temp folder (for git: `git archive <commit> <app-dir> | tar -x -C <temp>`). Never check out, edit or commit in a repo another session uses.
- Reuse installed dependencies (a junction or symlink to an existing `node_modules`, read only). Install nothing new unless the person agreed.
- Run the server on 127.0.0.1 only. If the project has a network guard for tests, start under it so any outside request fails loudly. Stub weather, news, maps and email, and say so in the limits.
- Use two server modes when the app has them: a seeded demo (existing company and data) and an empty sign-up mode (brand-new user). Use a fresh copy of the data for each task so tasks don't affect each other.
- Browser: Playwright driving installed Chrome (`channel: 'chrome'`, headless), from a copy already on the machine. Block every non-loopback request in the page. Phone 375×812, touch, 2x; desktop 1440×900; light and dark where it matters.
- Made-up data only (`example.test` emails, obviously fake names and companies, images marked "SAMPLE").

## Tasks
Pick 8–14 real tasks covering every role: the first-run path to first value, the daily core task per role, a rare-but-important task (change a setting, fix a mistake, reassign work, handle an absence), billing or payment, and a "find it" task (where do I change X?). If there's a baseline critique, rerun its tasks with the same names so the numbers compare.

## Counting rule (write it at the top of task-log.md)
- A click or tap = 1. Choosing from a dropdown = 2 (open + pick). Typing = 1 tap to focus, plus the characters counted separately.
- Taps made on purpose to see an error state are counted and marked; subtract them in the "minimum" figure.
- "Bad" taps are dead ends or refused buttons that a real person would hit.
- Machine times are a floor with no thinking time.

## For each task, record
A step table (screen, what was tapped or typed, taps, notes with screenshot names), totals, whether it worked, and the frictions found. Name screenshots by role, screen, width and theme and keep only useful ones (≤300). Keep an `INDEX.md` in `shots/`.

## Lane F: automated scans (same browser session)
- axe-core, if a copy is on the machine: run it on each main screen and list the serious and critical issues.
- Contrast of text against its real background, in both themes.
- Tap targets under 44 px on phone screens; overlapping tap areas.
- Console errors and failed requests on each screen.
- Time to interactive for each main screen on a throttled "slow 4G" profile.
- Pages that open scrolled down, layout shifts, text clipped at 320 px and 375 px.

## Always report what you couldn't test
For example outside services that were blocked on purpose, real GPS or camera, real phones, payments, email delivery, push alerts. Say which findings depend on the demo path rather than the real sign-in path.

Stop every server you started, and keep the scripts and raw logs in the run folder for the next round.
