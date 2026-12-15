In the [Docker version](Docker-version-and-its-MCP-server), and online with a [local agent](Connect-your-AI-agent-(MCP)), an MCP agent also has these tools, whether Expert mode is on in the tab or not:

- `get_process_report`: the report in Markdown, with or without 100 simulated instances;
- `update_elements`: documentation, assignee, systems, RACI, AI potential, risks, controls and requirements, user stories and acceptance criteria, probabilities, readable ids (`newId`), and the process identity on the diagram root;
- `export_diagram`: besides the diagram, the report, the procedure sheets, the documentation page, the RACI matrix, the user stories, the decisions, the forms and the files for Camunda;
- `set_report_commentary`: the process analysis;
- `get_decisions`, `set_decision_table`, `link_decision`, `test_decision`: decision tables;
- `get_task_forms`, `set_task_form`: task forms, the variables they fill in and the data check;
- `load_event_log`, `map_log_activities`, `apply_log_frequencies`, `check_conformance`, `get_log_summary`: the event log, never returning a case or resource name.

Six MCP prompts cover these functions: `propose_probabilities`, `rate_ai_potential` and `analyze_process` send the same request as **Propose probabilities**, **Which activities to hand to AI?** and **Co-pilot analysis**; `assess_compliance` writes risks, controls and requirements; `model_from_event_log` draws the process from a log; `fill_decision_table` sends the same request as **Fill in with the co-pilot**, in the [decision window](Decision-tables-(DMN)#dmn-copilot).

---

<sub>Page generated from the editor's help (v1.5.3). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
