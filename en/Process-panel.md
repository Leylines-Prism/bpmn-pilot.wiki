The right-hand panel shows the properties of the selected element, or of the process when nothing is selected. The button, right before **AI co-pilot** in the toolbar, hides it. Drag its left edge to widen it, double-click to restore the default width.

## Name, ID and Executable

The **General** group gives the displayed **Name**, the technical **ID** (unique, no spaces, to change only when an external tool requires it) and, for the process, the **Executable** box (`isExecutable`), useful only for a workflow engine. With pools, the process settings are in the pool's General group.

<a id="process-name"></a>
## Naming the main process

The main process has a **Name** too: click the canvas background and the panel shows the process with the **General** group open. While this name is empty, the breadcrumb of collapsed subprocesses, the **Map** and the panel header show the diagram name, in italics. The pencil, on hovering the first link of the breadcrumb or the process row of the Map, opens this field directly. The name is saved in the .bpmn file (`name` attribute of `bpmn:process`) and read by other BPMN tools. With pools, each pool's name is shown.

![The Diagram map open, the process row in italics “Purchase” with the pencil on its right, and the Process panel showing the same name in italics above the empty Name field.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/en-nom-processus.webp)

*Unnamed process: the diagram name in italics, and the pencil to name it.*

## Other groups

A click on its title folds a group; a dot marks a filled group. Fixed order: **General**, **Style**, the groups specific to the type (**Sub-level**, **AI agent**, **Timer**, **Message**…), **Documentation**, **Responsibilities (RACI)**. In [Expert mode](Turn-on-Expert-mode), an **Expert mode** divider comes before the groups of the [modules](Turn-on-Expert-mode#modules) turned on, in the order of their window.

| Group | Shown for | Content |
| --- | --- | --- |
| Style | Shapes and flows | Shape colors, text formatting, then copying and pasting the style (see [Colors and text](Colors-and-text)). |
| Documentation | All elements | Text describing the element, in Markdown, saved in the file (see [Documenting elements](Documenting-elements-(bpmn-documentation))). A pool has two fields, one for itself and one for its process. |
| Message, Signal, Error, Escalation | Events of that type (and receive or send tasks for Message) | The message, signal, error or escalation used, picked from a list shared by the whole diagram. Two events with the same reference point to the same message. |
| Timer | Timer events | The type (date, duration or cycle) and the value in ISO 8601 format, for example `PT1H` for one hour. |
| Link | Link events | The link name. A throw event jumps to the catch event with the same name. |
| Compensation | Compensation events | The activity to compensate, and whether to wait for the compensation to complete. |
| Multi-instance | Activities marked as multi-instance | The loop cardinality and the completion condition. |

<a id="responsibilities"></a>
## Responsibilities, systems and conditions (RACI)

The lane says which department acts. For each activity, set **Assigned to** (the R), the **Systems used**, and in the **Responsibilities (RACI)** group the **Accountable (A)**, **Consulted (C)** and **Informed (I)**. These fields feed the procedure sheets, the process report and the **RACI matrix (Excel)** export.

On a flow leaving an exclusive or inclusive gateway, **Condition** takes the rule in plain words ("Amount < 3000"). It is written to the standard `conditionExpression` element, and the [Camunda export](Export-for-Camunda-(8-and-7)) translates it for the engine.

![Process panel of the Write the HLD and LLD task: Assigned to Karim Benali, Systems used SD-WAN orchestrator, IPAM, wiki, Responsibilities (RACI) group with Accountable Engineering lead, Consulted Security and Informed Customer, then, under the Expert mode rule, Token simulation collapsed, the AI potential group with the AI-assisted rating and its reason, and Risks and compliance collapsed.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/en-panneau-raci.webp)

*Assigned to, Systems used, RACI and, in Expert mode, AI potential.*

![Process panel of the Yes flow leaving the decision: the Condition field holds Amount &lt; 3000.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/en-condition-flux.webp)

*The plain-words condition of a branch.*

![The documented process: the documentation badge on the tasks.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/en-exemple-documented.webp)

*The documented process.*

---

<sub>Page generated from the editor's help (v1.4.8). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
