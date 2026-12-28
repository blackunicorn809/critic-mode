---
name: critic-mode
description: Critic mode (also called critique mode) is a full, evidence-based critique of an app, website, file or service ("Steve Jobs approach"). It scores every area, times real tasks by counting taps, finds every friction from big to small, checks earlier fixes against what is really on screen, and ends with ranked fixes and ready-to-start build briefs. Use it whenever someone says "critic mode", "critique mode", "critique", "critic", "full app review", "judge the app", "rate everything", "why is this so complicated", "it's not intuitive", or asks for a usability or ease-of-use review of a whole product, screen set, document or service, even if they don't say "critique". It is not for a code review of a diff, a security review, or a single quick wording fix.
---

# Critic mode

A critique answers one question: **why is this harder to use than it should be, and what is the shortest path to simple?** It is evidence first. Every finding is either VERIFIED (seen on screen, timed, or traced to file:line) or marked OPINION.

## Warn before starting: it takes a long time

Say this to the person before any work, in plain words, and give your estimate from the sizing table:

| Size of target | Examples | Expect |
|---|---|---|
| Small | one screen, one document under 20 pages, one API | 30–90 min |
| Medium | a website, a 5–15 screen app, a long report or contract set | 2–4 h |
| Large | a multi-role app, a service with many flows | 4–10 h, often more |

For medium and large targets, recommend running it **overnight** or while the person is away. Before you start an overnight run, ask the person to keep the computer awake, plugged in and signed in (the desktop app has a keep-awake setting; use `mcp__ccd_host__request_keep_awake` when available). The run should finish without needing anyone. Ask every question up front (step 1), and keep writing progress to disk so a crash or a sleeping laptop loses nothing.

## The steps

### 1. Agree on scope (ask once, up front, with the multiple-choice dialog)
- **Target:** the app, folder, URL, file or service, and its version (commit, date).
- **Who uses it:** list the roles or audiences (for example owner, office staff, field worker; or reader, signer).
- **What it is for:** one sentence of intent. If the product has none, write one and flag it.
- **Depth:** quick (structure and wording only), standard (plus a hands-on run), or deep (plus competitor benchmarks and a fresh-eyes reviewer).
- **Limits:** read-only? local copy only? made-up data only? which hosts must never be touched? If you're not told, assume read-only, local, made-up data, and no live hosts.
- **Baseline:** is there an earlier critique? If so, this run must compare with it (step 6).

Then write `BRIEF.md` in a new dated records folder (for example `records/<target>-critique-YYYYMMDD/`) and start `progress.md` there.

### 2. Plan the lanes and run them in parallel
Split the work into independent lanes and give each one to a background subagent with a complete brief (it sees nothing else). Lanes:

| Lane | What it produces | Read |
|---|---|---|
| A. Hands-on run | Timed tasks with tap counts, screenshots, frictions | `references/hands-on-run.md` |
| B. Structure audit | Navigation map per role, every screen and how many ways in, duplicates, orphans, dead ends | `references/structure-audit.md` |
| C. Words | Every confusing, developer, legal or inconsistent phrase, with a rewrite, checked against the product's naming decisions | `references/structure-audit.md` (wording section) |
| D. Promise check | Every earlier "fixed", decided or approved item, checked against what really happens now | `references/promise-check.md` |
| E. Benchmarks (deep only) | How the best-rated apps in and outside the field handle the same tasks | `references/lenses.md` |
| F. Automated scans | Accessibility (axe if available), contrast, tap target sizes, page load time, console errors | `references/hands-on-run.md` |
| G. Real-user numbers | What real people struggle with: form retries, abandoned tasks, dead-end taps, no-result searches, unused features | `references/extras.md` |
| H. Second opinion (deep only) | A reviewer from another AI model critiques the same screenshots blind, so findings aren't one model's taste | `references/extras.md` |

Lane A also records short screen recordings of the 3 worst tasks (see `references/extras.md`), so the owner can watch the struggle on a phone instead of reading tap counts.

Lanes A and D find the most. Never skip D when there was an earlier critique or fix round, because "it says fixed but isn't" is what destroys trust in a product. In one real app's second round it found a style rule undoing a shipped fix and an approved feature that was never built.

For a file or document instead of an app: lane A becomes "do the reader's real tasks" (find the price, find the cancellation terms, sign) and you count page turns, look-ups and re-reads instead of taps. For a service or API: the tasks are a new user's first successful call, an error, and a change, and you count steps, docs pages opened and guesses.

### 3. Judge with the lenses
Score each area 1–10 and each role, using `references/lenses.md` (the "Steve Jobs" questions, the scoring scale, the friction format). The most useful question is: **what can be removed?** A critique that only adds features makes things worse. Count pages, buttons, fields, words and ways in, before and after.

### 4. Find the root causes
Group the frictions into 2–4 root causes, in plain words that the owner will recognise ("nothing was removed", "screens say one thing and do another", "each role gets the wrong-size app"). Fixes that only treat symptoms come back.

### 5. Rank the fixes and write build briefs
- Rank the top 15 fixes by (how many people it helps × how often) ÷ effort. Tag each one BROKEN (a defect or broken promise, can be fixed without a decision), REMOVE (merge or delete a duplicate) or YOUR CALL (needs the owner's decision).
- Group them into phases. Phase order: first make every screen tell the truth, then remove duplicates, then fit each role, then polish.
- For each phase write a ready-to-paste build brief: the folder and branch, the files, each fix with its friction number, what to stay out of (when phases run in parallel), the test commands, and the rules (no merge or deploy without the owner's yes). The aim is that the owner can say "start them" in the morning.

### 6. Compare with the last critique
When a baseline exists: a task table (old taps → new taps), the score change, and two lists, **Fixed** and **Still there**. Mark anything that got worse in red. Be honest. A higher score is earned only by evidence.

### 7. Deliver
- `REPORT.md` (short: verdict, scores, root causes, top 15, plan, what couldn't be tested) plus the lane files (`task-log.md`, `structure-audit.md`, `promise-check.md`, `shots/`). Use `references/report-template.md`.
- A private published page (Artifact) of the report, readable on a phone.
- Log one line in the project's decision log.
- Send a push notification when an overnight run finishes, if one is available.
- End by asking the owner with the multiple-choice dialog: which phase to start, plus any YOUR CALL items, with your recommendation first.

## Scheduled runs (the weekly overnight critique)
When the run is started by a schedule rather than a person, nobody can answer questions. Use the last round's `BRIEF.md` for scope, run the standard depth on the latest main, and compare with the last round. Don't build, merge or deploy anything. Deliver as in step 7, and lead the morning alert with the score change, anything that broke since last week (promise check) and the top 3 fixes. Setup details are in `references/extras.md`.

## Rules that keep it trustworthy
- **Read-only by default.** Run on a copy, on 127.0.0.1, with outside traffic blocked and made-up data. Never touch production or a live site, never open secrets (.env) or files the owner marked private.
- **Evidence over taste.** Every VERIFIED finding has a screenshot name or a file:line. Say what you could not test and why.
- **No finding is too small,** but rank them. The owner should be able to read only the top 5 and still act.
- **Plain language** in everything the owner reads: no rule IDs, no jargon, short sentences.
- **Keep the scripts.** Save run scripts and raw logs so the next round can be re-measured the same way, and say where they are.
- **Progress on disk.** Update `progress.md` after each lane finishes, so an interrupted run can resume instead of starting over.

## Project add-ons
If the project has its own design guide, naming decisions, review checklists or earlier critique folders, read them first and check the target against them.
