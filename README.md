# Optimization modeler

A browser tool for building linear optimization models without writing code. You state the decisions, objective and constraints in words, then build the model as algebra or as a table. The page solves it, graphs two-variable models and writes a plain-text report.

**Live page:** https://chapmjs.github.io/opt-modeler/

## What's here

| File | What it is |
| --- | --- |
| `index.html` | The whole app: page, styles, solver and graph in one file. Open it in any browser; no build step and no server. |

## How it works

- **Build:** write the model as algebra (`max: Profit = 40x1 + 30x2`, then one constraint per line) or fill in a table with dropdowns for max/min and ≤ / ≥ / =. The two views stay in sync.
- **Solve:** a two-phase simplex method in JavaScript, run in the browser. All variables are 0 or more.
- **Views:** results with slack and binding constraints, a graph for two-variable models, a spreadsheet layout, a text report and an optional read-only code view.
- **Saving:** models save in the browser's local storage only. Use **Copy model as JSON** to keep or share one.

## Status

Prototype. No accounts and no database yet. Planned: larger models built from sets and data tables, integer variables, what-if scenarios, and a TBL Studio embed.
