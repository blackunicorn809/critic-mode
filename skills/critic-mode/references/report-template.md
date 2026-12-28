# Report template

## REPORT.md (keep it to about one screen; detail lives in the lane files)

```
# <Target> critique, <round> (<dates>)

<Who asked and their words.> Version: <commit/date>. <Review only / what was touched.>
Page (private): <artifact link>

## Verdict: X/10 (was Y). <one sentence>
Why, in 2–4 root causes, plain words.
Roles: <role score, ...>

## Tasks, then and now
| Task | Before | Now | Could be |

## Top 15 fixes (BROKEN / REMOVE / YOUR CALL)
1. ...

## Plan
Phase N · <name> (<size>): fixes ..., what it removes, its test bar.

## Fixed since last time / Still there

## Couldn't test

## Sources
task-log.md, structure-audit.md, promise-check.md, shots/, scripts at <path>.
```

## Build briefs (one file per phase: `BRIEF-phaseN.md`)
Folder and branch to use (cut from <commit>), what to read first, the numbered fixes with friction numbers, what to stay out of (if phases run in parallel), the test commands, which checks and skills to run on changed screens, the report file to write, and the rules (commit and push the branch, open a PR; no merge or deploy without the owner's yes; ask with the multiple-choice dialog; made-up data only).

## Published page
Readable on a phone: the verdict and score first, root causes, role scores, the task table, the ranked fixes with tags, the plan, fixed/still there, limits, and sources. Calm, plain, no decoration that doesn't carry meaning.
