# Critic mode

A Claude skill that finds out why a product is hard to use.

It does your users' real tasks on a safe copy, counts every tap, scores each area out of 10, checks whether earlier fixes really happened, and ends with ranked fixes and build briefs.

Say **critic mode on my app** to start. A single screen takes about 30 to 90 minutes. A large app can take 4 to 10 hours or more.

It is told to review only: work on a local copy with made-up data, never touch a live site and never open secrets. Hands-on browser testing needs Playwright and Chrome.

## What it accesses

This plugin is written instructions only. It has no program code, hooks or servers of its own, and it sends nothing to its author. Claude follows the instructions with the tools and permissions you already gave it.

- **Reads:** the product you point it at, including its code, documents and earlier critique reports. It is told never to open secrets or files you marked private.
- **Runs:** a copy of the product on your own computer with made-up data, opened in your installed Chrome, with outside traffic blocked. It is told never to touch a live site.
- **Saves:** reports, screenshots, short recordings and test scripts in a folder in your project, plus one line in your decision log.
- **Creates a page:** a private report page on your Claude account.
- **Only in some runs:** deep reviews can look up public information about similar products, and can show screenshots of made-up data to a second AI tool that you set up and allowed. If you allow it, a review can read usage summaries your product already collects, by role and never by person.
- **Weekly runs:** only if you say yes to setting one up.

## Install

```
/plugin install critic-mode --marketplace blackunicorn809/critic-mode
```

Made by Allen Guerrero.
