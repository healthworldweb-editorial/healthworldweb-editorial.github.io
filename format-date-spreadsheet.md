---
title: "Format date spreadsheet"
---

# Format date spreadsheet

*Disclosure: written by the Health World Web editorial team, who publish [healthworldweb.com](https://www.healthworldweb.com/) and the sister site healthysupplements.us. This page has no affiliate links. General information, not legal or financial advice.*

Dates in spreadsheets break for one reason: the cell holds text, not a date. Text looks right and sorts wrong, and every calculation on it fails. Fixing that is the first step, formatting is the second.

**Check what the cell actually is.** Click it and look at the formula bar. A real date shows a consistent value there; text shows exactly what you typed. If the alignment differs from the numbers around it, it is probably text.

**Convert text to a date.** In Excel, Data, Text to Columns, finish on the column with the date format chosen. In Google Sheets, use DATEVALUE, or split the parts and rebuild with DATE(year, month, day). Do not retype hundreds of rows by hand.

**Then set the display format** without changing the value:

- Excel: right-click, Format Cells, Date, then pick or build the pattern. A custom format of yyyy-mm-dd sorts and reads unambiguously.
- Google Sheets: Format, Number, Custom date and time, same pattern.

**Use one format in the whole sheet.** A column with mixed formats sorts unpredictably and reads as carelessness.

**Watch the two traps:** a two-digit year, which some locales read as 19xx, and day-month versus month-day, which swaps silently for any date where both are 12 or under. Store the full four-digit year and check a few rows after importing.

**Keep dates as dates to the end.** If you must export to a system that wants text, format a separate column for it and keep the real date beside it.

Related: [start here](https://healthworldweb-editorial.github.io/start-here.html) for how these guides are written.
