Around each answer, the co-pilot shows what it understood, what the editor checked and where the result comes from.

![AI co-pilot panel after a purchase request: three points to clarify marked To decide, Important and Minor, each with the assumption used, the answer, the steps line, the report 7/7 checks passed, the comparison with the request with no difference found, the provider, model, duration and date line, the Retry with button and its model choice, and the destination line above the input.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-ia-controles.webp)

*Points to clarify, check report, traceability and destination, around an answer.*

- **Request review.** Before drawing a long description or a file, the model lists what is unclear or missing (actors, trigger, exceptions, delays). It knows the open diagram and the end of the chat: a request to change the diagram is not judged incomplete. Folded, the review fits on one line ("3 points to clarify, of which 1 to decide"); **Show** gives each point, with its severity (*To decide*, *Important*, *Minor*), the question and the assumption used. The diagram is drawn with these assumptions: answer in your next message to change one.
- **Steps.** Under the answer, one line sums up what the co-pilot did ("overall drawing · layout"). A click gives the detail, and the technical error of a step the editor refused, or a step [you declined](AI-co-pilot#copilot-consent). While it works, the status line names the current step and the time spent.
- **Check report.** After each change, the editor checks the diagram itself, with no AI, through seven checks (table below). bpmnlint warnings show in orange ("7/7 checks passed · 1 warning"); a click on a named element shows it on the canvas.
- **Follow-ups.** A decision table written by the co-pilot opens with **Open the table**, an exported file downloads with **Download**, under the answer.
- **Self-correction.** If a check fails, the model fixes it, two rounds at most. A fix that improves nothing is dropped.
- **Comparison with the request.** Once the drawing is done, the same model reads the diagram again from your words only, without the rest of the conversation, and lists the differences: missing step, step not requested, outcomes of a decision, role in the wrong lane. Ask "fix the differences" to correct them. Same conditions as the review: a message of 280 characters or more, or an attached file.
- **Traceability.** Provider, model, duration, time and attached files are noted under each answer. **Retry with** replays the request with the model chosen next to it; the new answer is marked "Retry".
- **Destination.** A line above the input says where the message goes.

Review, self-correction and comparison cost extra requests. **Review the request, correct automatically and compare with the request**, in **Options**, turns them off.

| Check | Reports for example |
| --- | --- |
| Readable file (well-formed XML) | unclosed tag, forbidden character, empty document |
| Valid BPMN elements (BPMN 2.0 metamodel) | unknown element or attribute in the BPMN namespace, unreadable value (extensions from other tools are accepted) |
| Links between elements (references and scopes) | duplicate or missing id, sequence flow leaving its process or subprocess, message flow inside a single pool, boundary event attached outside its container, default flow that does not start from its gateway, lane listing an element of another process |
| Every element drawn (DI) | model element never drawn, shape without bounds, flow with fewer than two points, element drawn twice, drawing pointing to a missing element |
| Opens again in the editor (bpmn-js reimport) | bpmn-js warning when reading the document again, beyond those already raised by the metamodel |
| Modeling rules (bpmnlint) | error from the recommended rules: isolated element, missing start or end, element without a name, superfluous gateway… (warnings are counted without failing the check) |
| Readable drawing (overlaps, labels and flow routes) | two shapes that overlap; as warnings, without failing the check: label lying on a shape or on another label, label cut by the border of a pool, a lane or an expanded sub-process, flow crossing a label, its own included, flow passing under a shape that is neither its source nor its target, two flows drawn on top of each other, slanted flow segment, sequence flow going leftward without looping back, two flows leaving or reaching a task or an event at the same point, more than 50 tasks, events and gateways on one level (above that, group steps into collapsed sub-processes) |

<a id="checks-mcp"></a>
## With an MCP agent

In the [Docker version](Docker-version-and-its-MCP-server), and online with a [local agent](Connect-your-AI-agent-(MCP)), `validate_diagram` returns the same report to an MCP agent, the `critique_description` prompt does the review, and `review_against_request` the comparison with the request. The agent has no self-correction loop: the rules the server gives it ask it to call `validate_diagram` when it finishes drawing.

---

<sub>Page generated from the editor's help (v1.5.2). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
