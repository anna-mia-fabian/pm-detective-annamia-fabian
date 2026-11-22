# Team Profitability Calculator — Christmas Reskin

Interactive calculator for planning team assignments and tracking project profitability.

## How to run

**No installation needed.** Just open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge).

```
calculator/
└── index.html   ← open this file
```

Double-click `index.html` or drag it into a browser window. The tool runs entirely in the browser with no server required.

## What the calculator does

- **Shows all 13 work packages** across 3 stages (Concept → 3D Production → Final Artwork)
- **Displays live KPIs**: Revenue, Cost, Profit, and Margin — updated instantly as you assign specialists
- **Specialist assignment modal**: click "Choose specialists" on any task to open a panel with all eligible candidates, filtered by role and date availability
- **Quality / Speed filters**: narrow candidates by quality rating (1–5) and pace (Slower / Standard / Faster)
- **Recommendation badge**: highlights the best balance of quality, speed, and cost among available candidates
- **Budget guard**: blocks assignments that would push total cost above the $5,363 cap (45% margin target)
- **Availability guard**: blocks assignments where a specialist doesn't have enough free days in the task's window
- **Language toggle**: switch between Ukrainian (UA) and English (EN) — top right corner

## Project parameters

| Parameter | Value |
|-----------|-------|
| Client rate | $300 / person-day |
| Base estimate | 32.5 person-days |
| Reserve | 6.5 person-days |
| **Total scope** | **39 person-days** |
| **Revenue** | **$9,750** |
| Cost cap (45% margin) | $5,363 |

## Files

```
calculator/
├── index.html          ← the calculator (open this)
├── README.md           ← this file
└── data/
    ├── roster.csv      ← team roster with availability and rates
    └── 08-rate-card.md ← rate card reference
```
