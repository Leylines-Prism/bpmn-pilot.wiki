**Camunda 8** and **Camunda 7**, in the **BPMN for Camunda** group of the Export menu, produce a file that opens in Camunda Modeler on the right platform:

- each process is marked executable;
- conditions are translated to FEEL (`=amount < 3000`) or JUEL (`${amount < 3000}`), from the Condition field or the flow label;
- an activity with an Assigned to becomes an assigned user task;
- a rule the engine cannot read stays in the label and appears in the list of conditions to write.

The open diagram does not change. Forms, connectors and variables are still to be defined in Camunda.

---

<sub>Page generated from the editor's help (v1.4.7). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
