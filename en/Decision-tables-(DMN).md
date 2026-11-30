A business rule task applies a decision: grant a loan, pick a price. The DMN standard, from the OMG like BPMN, describes it as a table: inputs, outputs, one rule per row. The editor links each task to its table, opens it in dmn-js and stores it in the .bpmn file.

![A Classify the change business rule task with its Table marker, and the Decision table (DMN) group of the Process panel: linked decision, table summary, Open the table and Unlink buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-dmn-task.webp)

*A task linked to its table: the marker on the canvas, the Decision table (DMN) group in the panel.*

![Inside the Manage the change subprocess: RFC raised, Classify the change (business rule task), Level? gateway to Standard, Normal or CAB, then MW scheduling.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-exemple-change.webp)

*The Manage the change subprocess, opened.*

![The Change approval level decision table in the DMN window: two inputs, one output, five rules.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-exemple-decision.webp)

*The approval level table.*

<a id="dmn-read"></a>
## Read a table: When… Then…

Each row is a rule. The **When** (and **And**) columns are the inputs, what the decision looks at. The **Then** columns are the outputs, what it decides. A rule applies when every input matches its cell. The **Annotations** column says why, with no effect on the result.

The **Dish of the day** example, taken from the official dmn-js examples, picks a dish from the season and the number of guests. With Winter and 12 guests, only rule 2 applies (`"Winter"`, `> 8`): the dish is "Pasta".

![The Dish Decision table of the Dish of the day example: Season and How many guests inputs, Dish output, six annotated rules. The test bench on the right, with Winter and 12, highlights rule 2 and answers Dish = Pasta.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-dmn-plat.webp)

*The Dish of the day example on the test bench: Winter and 12 guests give rule 2.*

<a id="dmn-feel"></a>
## Write a rule (FEEL)

The **+** under the table adds a rule. Each cell is written in FEEL, the DMN expression language. The column type (string, number, boolean, date…) is set by double-clicking its header, with its name and allowed values. The hit policy is chosen above the table. Cells that FEEL cannot read are reported in the panel, like the other findings.

| Cell | Example | Matches |
| --- | --- | --- |
| Text | `"Winter"` | exactly Winter. The double quotes are required: without them, Winter would be a variable name. |
| List | `"Winter","Spring"` | any of the values |
| Number | `12` | exactly 12 |
| Comparison | `<= 8`, `> 1000` | a number or a date above or below a threshold |
| Range | `[10..30]`, `]1000..5000]` | between two bounds, included with `[ ]`, excluded with `] [` |
| Negation | `not("Winter")` | anything but Winter |
| Any | `-` | any value, empty included |

An output is written the same way: `"Pasta"`, `10`, `true`.

<a id="dmn-hit-policy"></a>
## Hit policy

It says what to do when several rules apply. It is chosen above the table.

| Policy | Result |
| --- | --- |
| Unique | at most one rule may apply. Two rules together are an error in the table. The default. |
| First | the first rule that applies, from top to bottom. The order of the rows matters. |
| Priority | the rule whose output comes first in the output's allowed values. |
| Any | several rules may apply if they give the same output. |
| Collect | the list of the outputs of every rule that applies, or their sum, minimum, maximum or count. |
| Rule order | the list of the outputs, in row order. |
| Output order | the list of the outputs, in the order of the allowed values. |

<a id="dmn-empty"></a>
## An empty table

A table created from a task has a single **Input** column, a single **Output** column and no rule. A box under the table recalls the steps and offers **Fill in with the co-pilot**, **Open an example**, which shows Dish of the day without touching your diagram (**Close the example** takes you back to your table), and the link to this help. It goes away with the first rule.

![An empty Classify the change table, with under it the This table has no rule yet box: the When… Then… reading, four steps, and the Fill in with the co-pilot, Open an example and Help on decision tables buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-dmn-table-vide.webp)

*A table with no rule and its box.*

<a id="dmn-link"></a>
## Link a task to its table

Each business rule task carries a badge: **Table** opens the linked table, a dashed **+ Table** opens the **Decision table (DMN)** group, a red badge flags a missing decision. The group offers to create a table, link or import one, or have the co-pilot draft it. Once linked, it sums up the table and its findings.

<a id="dmn-window"></a>
## The decision window

The table opens full screen, editable as in Camunda Modeler: rules, columns, types, allowed values, hit policy. The **Requirements (DRD)** tab shows the decision diagram. **Decisions of the diagram…**, in the Expert menu, opens that tab directly with every decision of the file. Cells are written in FEEL: `"Pro"`, `< 1000`, `[1000..5000]`, `-` for "any".

**Back to the process** or <kbd>Esc</kbd> stores the changes in the diagram, in one undoable step.

![The decision window, full screen: Decision table and Requirements (DRD) tabs, the Assess the risk table with its Amount and Category inputs, its Risk output and three rules.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-dmn-table.webp)

*The decision table in its window, edited with dmn-js.*

<a id="dmn-test"></a>
## Test and compare a table

**Test** opens a test bench: enter one value per input, **Evaluate** highlights the matching rules and gives the result. **One case per rule** checks that each rule can fire. On a table with no rule, it says so instead of an empty result.

![The test bench to the right of the Assess the risk table: Amount 500, Category Individual, and the result of One case per rule, three cases as expected.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-dmn-bench.webp)

*The test bench: one case per rule, all as expected.*

**Compare** lists what changed since opening, or against a .dmn file, rule by rule.

![The comparison to the right of the table: one changed rule, Risk from low to medium, highlighted in orange in the table.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-dmn-compare.webp)

*A rule changed since the window opened.*

<a id="dmn-checks"></a>
## Table checks

With no AI, the editor flags an empty table, unquoted text, an output outside its allowed values, overlapping rules under the Unique policy, an allowed value no rule covers, a task without a decision. Findings show in the group, in the report and in `validate_diagram`.

<a id="dmn-files"></a>
## Files, My diagrams and Camunda 8

Decisions travel inside the .bpmn (`bpmnpilot:decisionModel`, `bpmnpilot:decisionRef`). For Camunda 8, the linked task also gets `zeebe:calledDecision`. **.dmn file (decisions)…**, under Open, imports a DMN 1.1 to 1.3 file. **Decisions (.dmn file)**, under Export, saves them separately. **My diagrams** files decision models under the **DMN** tag.

<a id="dmn-sheet"></a>
## Go through a spreadsheet (Excel, CSV)

**Sheet** exports the table to .xlsx or CSV, or replaces it with an imported sheet, after confirmation. The decision keeps its ID. The easiest way to write a sheet is to start from an export: column A holds the hit policy, row 1 names each column **Input**, **Output** or **Annotation**, and each following row is a rule.

![The Sheet menu open above the Assess the risk table: Export to Excel (.xlsx), Export to CSV, Import a sheet (.xlsx, .csv).](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-dmn-sheet.webp)

*The Sheet menu of the decisions window.*

<a id="dmn-copilot"></a>
## With the AI co-pilot

> [!NOTE]
> "Draft the decision table of the Assess risk task: request amount and customer category as inputs, risk level low, medium or high as output, one rule per case."

The co-pilot drafts the table and links it to the task. It can also derive it from an attached rate card or procedure.

**Fill in with the co-pilot**, in the window header and in the box of an empty table, hands it the table shown, starting from the decision name, the task that calls it, its documentation and the process. It names inputs and outputs, gives their allowed values, picks the hit policy, writes annotated rules and tries them one by one. Existing rules are kept, missing cases added. The window closes while it works. Its changes are [marked](AI-co-pilot) and undone with <kbd>Ctrl</kbd>+<kbd>Z</kbd>. With no AI model set, the button is greyed out and a says why.

In the **Decision table (DMN)** group, **✦ Draft it with the co-pilot** does the same for a task without a table, **✦ Fill in with the co-pilot** for a linked table still empty, and **✦ Explain and test with the co-pilot** has it summarize and try a filled table, without changing it. An MCP agent gets the same request with the `fill_decision_table` prompt.

---

<sub>Page generated from the editor's help (v1.5.1). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
