Around each answer, the co-pilot shows what it understood, what the editor checked and where the result comes from.

![AI co-pilot panel after a purchase request: three points to clarify marked Blocking, Important and Minor, the answer with its assumptions, the report 6/6 checks passed with 1 correction requested and 1 kept, the provider, model, duration and date line, the Retry from the same source button and the destination line above the input.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/en-ia-controles.webp)

*Points to clarify, check report, traceability and destination, around an answer.*

- **Request review.** Before drawing a long description or a file, the model lists what is unclear or missing (actors, trigger, exceptions, delays), with a severity and the question to settle. It draws right away, listing its assumptions. Answer in your next message to refine.
- **Check report.** After each change, the editor checks the diagram itself, with no AI, through six checks (table below).
- **Self-correction.** If a check fails, the model fixes it, two rounds at most. A fix that improves nothing is dropped.
- **Traceability.** Provider, model, duration, time and attached files are noted under each answer. **Retry from the same source** replays the request, for instance with another model.
- **Destination.** A line above the input says where the message goes.

Review and self-correction cost extra requests. **Review the request and correct automatically**, in **Options**, turns them off.

| Check | Reports for example |
| --- | --- |
| Well-formed XML | unclosed tag, forbidden character, empty document |
| BPMN 2.0 metamodel | unknown element or attribute in the BPMN namespace, unreadable value (extensions from other tools are accepted) |
| References and scopes | duplicate or missing id, sequence flow leaving its process or subprocess, message flow inside a single pool, boundary event attached outside its container, default flow that does not start from its gateway, lane listing an element of another process |
| Diagram (DI) | model element never drawn, shape without bounds, flow with fewer than two points, element drawn twice, drawing pointing to a missing element |
| bpmn-js reimport | bpmn-js warning when reading the document again, beyond those already raised by the metamodel |
| bpmnlint | error from the recommended rules: isolated element, missing start or end, element without a name, superfluous gateway… (warnings are counted without failing the check) |

<a id="checks-mcp"></a>
## With an MCP agent

In the [Docker version](Docker-version-and-its-MCP-server), and online with a [local agent](Connect-your-AI-agent-(MCP)), `validate_diagram` returns the same report to an MCP agent, and the `critique_description` prompt does the review. The agent has no self-correction loop: the rules the server gives it ask it to call `validate_diagram` when it finishes drawing.

---

<sub>Page generated from the editor's help (v1.4.7). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
