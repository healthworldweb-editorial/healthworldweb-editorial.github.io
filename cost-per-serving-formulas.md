---
title: "Cost per serving formulas for Google Sheets and Excel"
---

# Cost per serving formulas for Google Sheets and Excel

*Disclosure: written by the Health World Web editorial team, who publish [healthworldweb.com](https://www.healthworldweb.com/) and the sister site [healthysupplements.us](https://www.healthysupplements.us/). No affiliate links. General information, not medical advice.*

Put one product per row. Suggested columns:

| Column | Content |
|---|---|
| A | Product name |
| B | Final price (with tax and shipping) |
| C | Units in the bottle (capsules, scoops) |
| D | Units per serving |
| E | Amount of the ingredient per serving (mg) |

Then add these formulas in row 2 and fill down:

```
F2 (servings per bottle):  =C2/D2
G2 (cost per serving):     =B2/F2
H2 (cost per mg):          =G2/E2
```

Sort by column H to rank products by cost per milligram, and keep column E on the same basis for every row: elemental amount for minerals, the stated compound for others. If you take half a serving, change D to half of the label serving.

For a no-spreadsheet version, use our free [cost per serving calculator](https://www.healthworldweb.com/supplement-cost-per-serving-calculator/). For how to read each column's source on the label, see the [label guide](https://www.healthysupplements.us/how-to-read-a-supplement-label-directions-storage/). Related references: [serving-size traps](https://healthworldweb-editorial.github.io/serving-size-traps.html) and the [certificate of analysis guide](https://www.healthworldweb.com/supplement-certificate-of-analysis-guide/).
