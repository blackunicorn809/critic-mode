# Extras: real-user numbers, second opinion, recordings, weekly run

## G. Real-user numbers
Real behaviour beats a tester's guess. When the product has usage insights or analytics that the owner allows you to read:
- Pull 30-day summaries by role, never per person, and never typed content, locations or phone numbers. Use only what the product already collects and discloses.
- Look for: tasks started but not finished (and the step where people stop), forms needing more than one try (and which field failed), Back or Cancel taps right after opening a screen, searches with no result, help pages opened, features nobody uses, slow screens on real phones, and crashes by device.
- Join them to the hands-on frictions. A friction that real numbers confirm moves up the ranking; a feature nobody uses is a REMOVE candidate.
- If no real data exists yet, say so in "Couldn't test", and list which numbers would settle the open questions.
If usage insights are planned but not live yet, wait until they are switched on and covered by the product's terms and privacy policy.

## H. Second opinion
One model's taste is a bias. In deep runs, give a different AI model the screenshots, the task tables and the product's one-sentence intent (no findings), and ask it for its own top 15 frictions and scores. Use one that is set up on this machine and that the owner has allowed. Then:
- Findings both reviewers found: confidence up.
- Findings only one found: check them on screen before including them, and label the source.
- A big gap between the two scores: say so and explain why.
Never send secrets, real customer data or private files to the other model; screenshots of made-up data only.

## Screen recordings
In lane A, record the 3 worst tasks (the most bad taps or the longest compared with "could be"), one phone and one desktop if both matter:
- Playwright `recordVideo` on the browser context (size 375×812 for phone). Keep each clip under 60 seconds and cut waiting time.
- If ffmpeg is on the machine, also make a GIF (about 10 fps, 360 px wide) for viewing on a phone. Install nothing without asking.
- Name them `rec-<task>-<width>.webm/.gif`, list them in `shots/INDEX.md`, and send the GIFs to the owner with the report (SendUserFile, or embed them in the published page).

## Weekly overnight run (scheduled)
Set up once, with the owner's yes, as a scheduled task (the scheduled-tasks tool, or `/schedule` for a cloud run if the code is on GitHub):
- When: one night a week (for example Sunday 1:00 a.m. local), on the latest main.
- Prompt: "Run critic-mode on <target> at the latest main, standard depth, scheduled run: use <last round folder>/BRIEF.md for scope and compare with the last round. Review only. Write to records/<target>-critique-<date>/, publish the page, and send the morning alert."
- The computer must be awake and online for a local run. Prefer the cloud for weekly runs when possible, but a cloud run can't reach local-only folders or machines.
- The morning alert: score change, anything that broke since last week, the top 3 fixes and the page link. Nothing is started or changed until the owner says so.
