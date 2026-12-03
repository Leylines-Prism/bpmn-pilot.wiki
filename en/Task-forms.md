A user task asks a person for something: an amount, a category, an approval. The **Task forms** module describes what they enter, with form-js, the bpmn.io form editor that Camunda uses too. The form is stored in the .bpmn file, on the task. Turn the module on in [Choose modules](Turn-on-Expert-mode#modules): it is off by default.

![The user task Enter the expense claim with its Form badge, and the Form group of the Process panel: two fields, Amount and Category, the variables filled in, and the Edit the form, Export .form and Remove buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-form-task.webp)

*A task and its form: the badge on the canvas, the Form group in the panel.*

<a id="form-create"></a>
## Create a form

Each user task carries a badge: **Form** opens its form, the dashed **+ Form** opens the **Form** group of the panel. The group offers **+ Create a form**, **Import a .form file…** or **✦ Draft it with the co-pilot**. A plain task becomes a user task. A start event can also carry the form that starts the process.

<a id="form-edit"></a>
## The form window

The form opens full screen. Drag components (text field, number, date, checkbox, select, radio buttons, group…) and set them up on the right: label, **key**, required, values, display conditions. The key is the name of the process variable the field fills in: `amount`, `category`. The **Preview** tab shows the form as the person will see it: **Submit** shows the data it would fill in, or its errors.

**Back to the diagram** or <kbd>Esc</kbd> stores the changes in the diagram, as one step you can undo.

A duplicate key, or a key that is not a variable name (`1abc`, `my-amount`), is reported under the header while you edit. In **Preview**, the **Test data** box takes the process variables as JSON, for example `{ "lines": [{ "id": 1, "name": "Meal" }] }`, then **Apply**: tables, document previews, options taken from a variable, conditions and texts use them. This data stays in the page, never in the diagram. The preview loads no external content (an image from another site, an iframe, a document): a banner names them, and they will show in the application that runs the form.

![The form window: the component palette on the left, the Expense claim form in the middle with Amount and Category, the settings of the selected field on the right, and the Edit and Preview tabs.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-form-editor.webp)

*The form window, edited with form-js.*

<a id="form-data"></a>
## Data check

A branch that tests `Amount > 500` reads the variable `amount`. As soon as the diagram has a form, validation warns when a gateway or decision table reads data no earlier form fills in: in the engine, it would be empty. The **Condition** field, the flow label, FEEL and the inputs of a linked DMN table are read. The finding shows on the canvas, in the report and in `validate_diagram`.

<a id="form-simulation"></a>
## During the simulation

In the [token simulation](Simulation-and-heatmap), the token stops on a task with a form, which opens on the right. **Submit and continue** keeps your answers and sends the token on, **Skip** sends it on without input. The answers pick the branches of exclusive gateways: first true condition, otherwise the default flow. A gateway whose branches carry answers ("Transport", "Meal") reads the variable named after it (`category` for "Category"), as in the [Camunda export](Export-for-Camunda-(8-and-7)). Answers start over at each reset.

![Simulation running: the token waits on Enter the expense claim, and the form open on the right shows Amount 742 and Category Meal, with the Skip and Submit and continue buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-form-simulation.webp)

*The form during the simulation: the answer Meal sends the token to the meal receipt check.*

<a id="form-files"></a>
## Files and Camunda 8

The form travels in the .bpmn (`bpmnpilot:taskForm`). For Camunda 8, the task also gets `zeebe:formDefinition` with the form id. **Task forms (.form files)**, in Export, saves the forms as .form files (a .zip when there are several), to deploy with the process. **Export .form**, in the group, exports a single one. A Camunda Modeler .form file can be imported from the group.

A form that form-js cannot open (two fields on the same key, a component from a newer version) stays as it is in the diagram: the window says why, and **Export .form** gives it back so you can fix it. A form whose text is damaged gets the **Unreadable** badge; the group offers **Export its text** or to replace it, and <kbd>Ctrl</kbd>+<kbd>Z</kbd> brings the old one back.

<a id="form-copilot"></a>
## With the AI co-pilot

> [!NOTE]
> "Write the form of the task Enter the expense report: amount, category (transport, meal, lodging), date of the expense and a required receipt. Reuse the variables read by the next gateways."

The co-pilot writes the form with the keys the process reads later. **✦ Review with the co-pilot** has it check an existing form, without changing it.

---

<sub>Page generated from the editor's help (v1.5.2). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
