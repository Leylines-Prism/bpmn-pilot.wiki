BPMN 2.0 already has a shape for a step handed to an AI agent: the ad-hoc sub-process, whose activities are not connected. Whoever runs it picks which ones to start. For an agent, these are its tools.

1. Select a task. In the **AI agent** group, check **AI agent step**: it becomes an ad-hoc sub-process marked **AI agent**.
2. Place one task per tool inside it, with no flows, start or end.
3. Describe in the documentation what the agent decides alone and what it must not do.
4. **Complete the pattern** adds what is missing: a human review right after the step, and a boundary timer leading to manual handling.

![The ad-hoc sub-process Qualify the request, marked with the AI agent badge, with three service tasks inside: Read the attachments, Look up the customer file, Compute the score. After it, the user task Review the agent's proposal; on its boundary, a Time limit exceeded timer leads to Handle it manually. On the right, the AI agent group of the panel, box ticked, with the note Review and exit are in place.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/en-agent-ia.webp)

*A completed AI agent step: its tools, the review by a person and the exit on a time limit.*

The [checks](Check-and-tidy-up) flag a step without human review or without a fallback (rules `bpmnpilot/agent-review` and `bpmnpilot/agent-escalation`). The marking lives in the `bpmnpilot:agent` attribute: other tools see an ordinary ad-hoc sub-process.

---

<sub>Page generated from the editor's help (v1.5.0). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
