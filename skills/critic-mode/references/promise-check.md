# Lane D: promise check (claims against reality)

Teams believe what their reports say. This lane checks whether what was promised is really there.

## Collect the promises
- Earlier critique reports: every finding marked fixed.
- Phase and build reports, PR descriptions and release notes: every "changed", "removed" and "now shows".
- Decision logs: every item the owner approved or decided (these often get decided and never built).
- On-screen promises: labels like "(optional)", "Nothing needs you", "Saved", "Opens on the Dashboard", "You can change this in Settings", invitation texts that describe what the person will get.

## Check each one
For each promise, find the evidence on the running copy (a screenshot or a step in a task) or in the code at the version under review. Mark it:
- **Kept:** works as stated.
- **Broken:** says one thing, does another (for example a style rule overriding `hidden`, a label saying optional while the field is required, an all-clear shown while there are problems).
- **Never built:** decided or approved, but not in the code.
- **Partly:** works on one path (for example the list), not on another (the open item).

Watch for automated tests that pass while the real browser shows something else (for example jsdom ignores CSS). When you find one, say which test should have caught it and how.

Output: `promise-check.md`, a table: promise · source (file/report/decision, date) · status · evidence · fix size. Broken and never-built items go into the top 15 automatically, tagged BROKEN.
