## BPMN checks (bpmnlint)

[bpmnlint](https://github.com/bpmn-io/bpmnlint) checks the diagram as you draw: a red badge for an error, an orange one for a warning. On hover, the message and the rule, with a link to its explanation. The counter, at the bottom of the canvas, totals the whole diagram, collapsed subprocesses included, and names the level of findings found elsewhere ("level “Site rollout”"). A click goes to the next finding, errors first, on the right level. The eye hides or shows the badges.

![The Manage the change subprocess open, with no badge, and the counter at the bottom: 1 error, level “Site rollout”, with the eye button next to it.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/en-compteur-niveau.webp)

*The counter says where the error is.*

![The Site rollout level open, the unnamed task selected with its red badge and its message: Element is missing label/name.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/en-compteur-clic.webp)

*The click opens the level and shows the faulty element.*

<details>
<summary>The 28 rules checked, with their explanation</summary>

| Rule | What it checks | Nature | Level |
| --- | --- | --- | --- |
| [`start-event-required`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/start-event-required.md) | Every process and subprocess has a start event. | Best practice | Error |
| [`end-event-required`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/end-event-required.md) | Every process and subprocess has an end event. | Best practice | Error |
| [`no-implicit-start`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-implicit-start.md) | No element starts the process in place of a start event (element with no incoming flow). | Best practice | Error |
| [`no-implicit-end`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-implicit-end.md) | No element ends the process in place of an end event (element with no outgoing flow). | Best practice | Error |
| [`no-disconnected`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-disconnected.md) | Every element is connected to the rest of the process. | Best practice | Error |
| [`label-required`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/label-required.md) | Tasks, events and gateways have a label. | Best practice | Error |
| [`conditional-flows`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/conditional-flows.md) | A flow leaving a conditional split has a condition, unless it is the default flow. | Standard | Error |
| [`no-implicit-split`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-implicit-split.md) | A task does not split into several unconditional flows: add a parallel gateway. | Best practice | Error |
| [`fake-join`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/fake-join.md) | A task does not receive several incoming flows: add a joining gateway. | Best practice | Warning |
| [`no-gateway-join-fork`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-gateway-join-fork.md) | A gateway does not both join and split. | Best practice | Error |
| [`superfluous-gateway`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/superfluous-gateway.md) | A gateway with a single incoming and a single outgoing flow does nothing. | Best practice | Warning |
| [`superfluous-label`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/superfluous-label.md) | A plain flow, without a condition or a splitting gateway, needs no label. | Best practice | Warning |
| [`superfluous-termination`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/superfluous-termination.md) | A terminate end event is superfluous when it is the only end of the process. | Best practice | Warning |
| [`no-multi-instance-termination`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-multi-instance-termination.md) | In a multi-instance subprocess, a terminate end only stops the current instance, not the others. | Best practice | Warning |
| [`no-duplicate-sequence-flows`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-duplicate-sequence-flows.md) | No two identical flows connect the same elements. | Best practice | Error |
| [`no-overlapping-elements`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-overlapping-elements.md) | Shapes do not overlap and stay inside their container. | Best practice | Warning |
| [`no-inclusive-gateway`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-inclusive-gateway.md) | The inclusive gateway is discouraged: it is hard to read. | Best practice | Warning |
| [`no-complex-gateway`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-complex-gateway.md) | The complex gateway is discouraged: the standard allows it, but its rule is hard to read. | Best practice | Warning |
| [`event-based-gateway`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/event-based-gateway.md) | An event-based gateway has at least two outgoing flows, none of them conditional. | Standard | Error |
| [`single-blank-start-event`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/single-blank-start-event.md) | A process has at most one untyped start event. | Best practice | Error |
| [`single-event-definition`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/single-event-definition.md) | An event has only one type (message, timer, signal…). | Best practice | Error |
| [`sub-process-blank-start-event`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/sub-process-blank-start-event.md) | A subprocess starts with an untyped start event. | Standard | Error |
| [`event-sub-process-typed-start-event`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/event-sub-process-typed-start-event.md) | An event subprocess starts with a typed start event. | Standard | Error |
| [`ad-hoc-sub-process`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/ad-hoc-sub-process.md) | An ad hoc subprocess contains no start or end event. | Standard | Error |
| [`link-event`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/link-event.md) | Link events come in pairs (throw and catch) with the same name. | Standard | Error |
| [`global`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/global.md) | Messages, signals, errors and escalations have a unique name and are used at least once. | Best practice | Warning |
| [`no-bpmndi`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-bpmndi.md) | Every process element has a shape on the diagram. | Standard | Error |
| `bpmnpilot/event-triggers` | Each event has only a trigger the standard allows for its kind: no timer end event, no error start event outside an event subprocess, no non-interrupting error, cancel only in a transaction. See the [event matrix](BPMN-symbol-memo#event-matrix). | Standard | Error |
| `bpmnpilot/gateway-branch-names` | Each branch leaving an exclusive or inclusive gateway carries the answer it stands for ("Yes", "No", "Amount > 3000"). As soon as one branch has a condition, `conditional-flows` takes over. | Good practice | Warning |
| `bpmnpilot/agent-review` | The result of an [AI agent step](Model-an-AI-agent-(ad-hoc-sub-process)) goes through a person (user or manual task) on every path, before an end. | Good practice | Warning |
| `bpmnpilot/agent-escalation` | An [AI agent step](Model-an-AI-agent-(ad-hoc-sub-process)) has an exit if the agent fails or takes too long: a boundary event (timer, error, escalation…). | Good practice | Warning |

</details>

To learn the notation:

- [Camunda BPMN reference](https://camunda.com/bpmn/reference/): each symbol and its use.
- [Camunda Academy](https://academy.camunda.com/page/bpmn): online courses on BPMN modeling.
- YouTube channel [@mooccartopros4603](https://www.youtube.com/@mooccartopros4603): video lessons (in French).
- [BPMN 2.0 poster](https://bpm-conference.org/assets/docs/bpmn-poster/BPMN2_0_Poster_EN.pdf) (PDF): every symbol on one page.

## Tidy up (auto layout)

**Tidy up**, at the bottom of the palette below the Palette button, lays out the whole diagram from left to right, after confirmation: useful after an import or an AI drawing. At each gateway, the branch that leads to the most elements stays on the line, and shorter branches (rejection, abandonment) go below. Loop backs that run along another flow or cross a shape are redrawn, and a label lying on a flow moves aside. **Undo** restores the previous layout.

![The version to fix, with the checking counter showing the errors.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/en-exemple-broken.webp)

*Errors reported by the checks.*

---

<sub>Page generated from the editor's help (v1.5.3). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
