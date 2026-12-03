**Simulation** puts a play button on each start event. A click sends a token along the flows; at exclusive gateways, you pick the path, or the [autopilot](Simulation-and-heatmap#autopilot) does. The slider at the bottom of the canvas sets the speed, the log lists the steps. The canvas is locked, and the co-pilot commands of the Expert menu greyed out, until **Stop simulation**.

A token marks where a process instance stands, that is one real run of the process, such as one order. A parallel split gives the same instance several tokens.

![A token runs through the purchase process, at 0.5× then 3×](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/docs/token-simulation.gif)

*A token slowed down, then sped up with the speed slider.*

![Simulation running: a token is on the first task, and the gateway button picks the path.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-simulation.webp)

*A simulation running: the token moves from task to task.*

<a id="probabilities"></a>
## Branch probabilities

On a flow leaving a gateway, the **Probability (%)** field of the **Token simulation** group sets its share. Flows without a value split the rest. At an inclusive gateway, each flow is drawn by its own probability.

**Propose probabilities** asks the co-pilot for them, based on labels and documentation. Its values carry "Proposed by the AI co-pilot, to review" until you change them or check **Keep the co-pilot's value**. The value is written to the `bpmnpilot:probability` attribute.

<a id="autopilot"></a>
## Gateway autopilot

**Autopilot**, in the speed frame, lets each gateway pick its branch when a token arrives, like [Run N instances](Simulation-and-heatmap#heatmap): from the flow probabilities, or the [decision table](Decision-tables-(DMN)) just before. An inclusive gateway takes each branch by its probability, at least one. Several instances in a row show the actual distribution, visible on the heatmap. A click on a gateway's button forces the branch until the next token. Off by default; the choice is kept in your browser.

![Simulation with the Autopilot button on in the speed frame: the gateway picked its branch, colored, the other one greyed out.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-pilote-auto.webp)

*The autopilot picks the branch for each token.*

<a id="process-goals"></a>
## Process goals

In the same group, a goal sits on what it measures: the share of instances ending at an **end event** (at least 80% approved), or the number of passes per 100 instances on an **activity** (at most 15 document requests). After a simulation run, the [report](Process-report) says whether it is met.

![Token simulation group of the Process panel for the end event Service live: Goal, share of instances (%) set to 80, and Goal is a minimum (at least).](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-objectif.webp)

*A goal on an end event.*

<a id="heatmap"></a>
## Heatmap

The heatmap colors each element and flow by the number of tokens that went through, from pale blue to red. It shows paths never taken, steps nearly everything goes through, and rework loops.

1. Start the simulation and turn on **Heatmap**, in the speed frame.
2. **Coverage:** send a few tokens down different paths. What stays dashed grey is never reached.
3. **Distribution:** set the probabilities, enter a number of instances (up to 10,000) and click **Run**. The result is instant.
4. Read the badges: "31 · 31%" gives passes and share of instances, "131 · 1.3×" flags a loop.
5. **Deadlocks:** a red "47 blocked" badge on a merge counts the instances that could never complete. A token waits there for a branch that was not taken, for example a parallel merge placed after an exclusive split. The legend gives the total, and the [report](Process-report) turns it into an error finding with its improvement area.

After a business rule task linked to a [decision table](Decision-tables-(DMN)), a gateway without probabilities splits instances by the table's rules. The heatmap counts passes, not durations or costs. The PDF report includes it as long as the diagram does not change.

![The branch probability in the Process panel, then the heatmap after 200 instances](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/docs/heatmap.gif)

*A probability set on a branch, then 200 instances computed at once.*

![Heatmap after 100 instances on the internal purchase: budget check in red, run more than once per instance, less used branches in yellow, with each activity's badge and the legend.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-heatmap.webp)

*The map after 100 instances: the budget check, in red, is the busiest activity.*

![Heatmap after 100 instances on a process where an exclusive split leads to a parallel merge: red badge 100 blocked on the merge, and Ship in dashed grey, never reached.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-instances-bloquees.webp)

*A parallel merge after an exclusive split: no instance completes.*

![The heatmap after 1,000 instances: Run the site survey in red, reached again through the findings loop.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-exemple-simulation.webp)

*The heatmap after 1000 tokens.*

---

<sub>Page generated from the editor's help (v1.5.2). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
