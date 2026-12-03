**Camunda 8** and **Camunda 7**, in the **BPMN for Camunda** group of the Export menu, produce a file that opens in Camunda Modeler on the right platform:

- each process is marked executable;
- conditions are translated to FEEL (`=amount < 3000`) or JUEL (`${amount < 3000}`), from the Condition field or the flow label;
- an activity with an Assigned to becomes an assigned user task;
- a rule the engine cannot read stays in the label and appears in the list of conditions to write;
- a business rule task linked to a table calls its decision (`zeebe:calledDecision` for Camunda 8, `camunda:decisionRef` for Camunda 7). The `.dmn` file is deployed with it.

The open diagram does not change. Forms, connectors and variables are still to be defined in Camunda.

<a id="camunda-check"></a>
## Camunda check

On every export, the file goes through the rules Camunda publishes itself (`bpmnlint-plugin-camunda-compat`, those of Camunda Modeler), for Camunda 8.10 or 7.24. The status bar says "validated for Camunda 8.10", or what remains. When there is something to see, a window sorts the findings into three groups:

- **Not supported**: an element or setting this version refuses. The diagram must change, or the deployment fails.
- **To complete in Camunda Modeler**: an engine setting a documentation model does not carry, such as the job type of a service task or the message of an event. Normal before a deployment.
- **Warnings**: they do not prevent the deployment.

The messages are Camunda's, in English. For Camunda 7, the published rule set only checks the history time to live, which the export always writes. An MCP agent gets the same check with `validate_diagram` and `target`, or in the result of `export_diagram`.

---

<sub>Page generated from the editor's help (v1.5.2). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
