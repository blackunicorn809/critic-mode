# Extras: real-user numbers and recordings

## G. Real-user numbers
Real behaviour beats a tester's guess. When the product has usage insights or analytics that the owner allows you to read:
- Pull 30-day summaries by role, never per person, and never typed content, locations or phone numbers. Use only what the product already collects and discloses.
- Look for: tasks started but not finished (and the step where people stop), forms needing more than one try (and which field failed), Back or Cancel taps right after opening a screen, searches with no result, help pages opened, features nobody uses, slow screens on real phones, and crashes by device.
- Join them to the hands-on frictions. A friction that real numbers confirm moves up the ranking; a feature nobody uses is a REMOVE candidate.
- If no real data exists yet, say so in "Couldn't test", and list which numbers would settle the open questions.
If usage insights are planned but not live yet, wait until they are switched on and covered by the product's terms and privacy policy.

## Screen recordings
In lane A, record the 3 worst tasks (the most bad taps or the longest compared with "could be"), one phone and one desktop if both matter:
- Playwright `recordVideo` on the browser context (size 375×812 for phone). Keep each clip under 60 seconds and cut waiting time.
- If ffmpeg is on the machine, also make a GIF (about 10 fps, 360 px wide) for viewing on a phone. Install nothing without asking.
- Name them `rec-<task>-<width>.webm/.gif`, list them in `shots/INDEX.md`, and link them in the report.

