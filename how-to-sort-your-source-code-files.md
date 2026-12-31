---
title: "How to sort your source code files"
---

# How to sort your source code files

*Disclosure: written by the Health World Web editorial team, who publish [healthworldweb.com](https://www.healthworldweb.com/) and the sister site healthysupplements.us. This page has no affiliate links. General information, not legal or financial advice.*

A folder of code files is either easy to open six months later or it is not. The difference is rarely talent; it is three decisions made once.

**1. One folder per kind of thing.** At the top level, keep the same small set everywhere:

- `src/` or `app/` - the code that runs
- `assets/` - images, fonts, sounds
- `docs/` - notes, decisions, how to run it
- `tests/` - checks, mirroring the source layout
- `scripts/` - one-off helpers you run by hand

Anything that does not fit gets its own folder with a README line saying what it is for. Do not leave loose files at the root.

**2. Name files so they sort the way you think.** Lowercase, words joined by hyphens, no spaces, no dates at the front unless the file is genuinely a log. `user-settings.py` sorts near `user-session.py`, which is what you want. `final.py`, `final2.py`, `final-real.py` is what you do not want.

**3. Mirror the structure in the tests.** If `src/billing/invoice.py` exists, the test lives at `tests/billing/test_invoice.py`. When the test folder looks like the source folder, finding the test for a file takes one guess instead of a search.

Two small habits that keep it sorted:

- When you move a file, move its test and its import in the same commit. Half-moved files are how folders rot.
- Keep a `docs/structure.md` with one line per top-level folder. When you cannot write the line, the folder probably should not exist.

Sorting is not about tidiness for its own sake. It is so the next change lands in an obvious place, and so the review shows only what actually changed.

Related: [start here](https://healthworldweb-editorial.github.io/start-here.html) for how these guides are written.
