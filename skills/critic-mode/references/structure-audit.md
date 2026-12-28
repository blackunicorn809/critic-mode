# Lanes B and C: structure audit and words

Work from the code at the exact version (for git, use `git show <commit>:path` and `git grep <pattern> <commit>`; don't check out another session's repo) and, where possible, from the running copy (dump real menus per role, which is better than guessing from code).

## B. Structure
1. **Navigation map per role**, desktop and phone: every menu item, tab, header button, floating button and card action that leads somewhere. Count them, and compare with the baseline.
2. **Every screen, dialog and wizard:** name, file, which roles reach it, and how many ways in. Flag:
   - duplicates (two screens doing the same job; the same setting in 2+ places)
   - orphans (reachable only by URL, or by nobody)
   - dead ends (a screen telling you to do something you can't reach)
   - features a role can see but not use
   - the menu label differing from the page title
3. **Choice overload:** the forms and screens with the most fields, buttons and settings; settings a typical customer never needs; switches that should be defaults.
4. **Help text that explains how the system works.** This is a design smell. List the longest ones with file:line.
5. **Root cause in the code,** when visible: for example layers wrapping layers, renaming at the end instead of in the screen, old pages still loaded.

## C. Words
- Check every user-visible string against the product's naming decisions (one name per thing). Count leftovers by old name, with file:line.
- Developer words visible to users: ids, versions, status codes, enum values, raw dates, server or port messages, file paths.
- Legal or compliance notices on everyday screens: move them to Help, or show them once.
- Buttons should say what happens. An action keeps its name ("Send" → "Sent"). Errors say what is wrong and how to fix it.
- For each confusing line, give a rewrite in plain words.

Output: `structure-audit.md` with these sections plus a top-20 table (where · who · what's wrong · simpler version · size · impact).
