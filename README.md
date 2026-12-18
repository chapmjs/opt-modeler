# Optimization modeler

A browser tool for building linear optimization models without writing code. You state the decisions, objective and constraints in words, then build the model as algebra or as a table. The page solves it, graphs two-variable models and writes a plain-text report.

**Modeler:** https://chapmjs.github.io/opt-modeler/
**Grader:** https://chapmjs.github.io/opt-modeler/grader.html

## What's here

| File | What it is |
| --- | --- |
| `index.html` | The modeler: build, solve, graph, report, export and import. |
| `grader.html` | The grader: drop a key model and a Canvas submissions zip (or .json files) to get one table of every student's result, with a CSV download. |
| `lp.js` | The two-phase simplex solver both pages use. |

No build step and no server: open the pages in any browser.

## How it works

- **Build:** write the model as algebra (`max: Profit = 40x1 + 30x2`, then one constraint per line) or fill in a table with dropdowns for max/min and ≤ / ≥ / =. The two views stay in sync.
- **Comments:** start a line with `#` (or `//`) to add a note above the next line, or add `# note` at the end of a line. Comments are kept when you switch to the table and back, and they are saved in exported files and in TBL Studio submissions.
- **Solve:** a two-phase simplex method in JavaScript, run in the browser. All variables are 0 or more.
- **Views:** results with slack and binding constraints, a graph for two-variable models, a spreadsheet layout, a text report and an optional read-only code view.
- **Saving:** models save in the browser's local storage. **Export** saves a model as a `.json` file (with the model name and student name inside), and **Import** opens one again.

## Homework through Canvas

1. Students build the model, fill in Student name, click **Export**, and upload the `.json` file to a Canvas file-upload assignment (allowed extension: `json`). They also paste the **Report** text into the submission.
2. In Canvas, **Download Submissions** gives one zip.
3. On the grader, drop your key model, then the zip. The table shows each student's status, objective, plan and whether it matches the key. **Open** loads a student's model in the modeler.
4. The grader flags two files with the same saved time (one file submitted twice) or the same student name inside.

## Status

Prototype. No accounts and no database yet. Planned: larger models built from sets and data tables, integer variables, what-if scenarios, and a TBL Studio embed.
