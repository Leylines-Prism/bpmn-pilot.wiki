Your software (ERP, CRM, ticketing tool) records what actually happened: for each case (one process instance), which step and when. **Analyze an event log (process mining)** compares this log with the diagram.

1. Pick a CSV (one row per step done) or an XES file, compressed or not. **Try with the example** loads 412 fictitious orders.
2. Check the guessed columns: case, step and date are required, end and resource optional.
3. Check how each step of the log maps to an element of the diagram.
4. **Analyze**.

The panel that opens has three tabs:

- **Passes**: the heatmap with real figures. **Apply the log percentages to the gateways** writes the observed shares into the [probabilities](Simulation-and-heatmap#probabilities).
- **Durations**: the median wait before each step. The three longest are marked as bottlenecks.
- **Deviations**: the share of conforming cases, the fitness (from 0 to 1), and deviations from most to least frequent. A click selects the element.

![The order diagram with the Process mining panel on the Deviations tab: 84% of cases follow the diagram, four deviations listed, and red badges on Check payment, Check stock and Invoice.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-log-deviations.webp)

*The bundled example: 345 orders out of 412 follow the diagram, and the invoice goes out before shipping 26 times.*

Without a diagram, **Draw the process from the log…** derives a first version, with no AI and exclusive gateways only. **Ask the AI co-pilot** sends it the totals for a finer model.

![The analysis dialog: 412 cases, 2,468 events, and for each step of the log its row count and the matching diagram element.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-log-steps.webp)

*Each step of the log finds its diagram element.*

![The process derived from the log, with the Steps shown and Paths shown sliders, and the Ask the AI co-pilot and Replace the diagram buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-log-discovery.webp)

*The process derived from the log, rare paths hidden.*

The log stays in your browser. Only totals leave it, and only if you check **Keep the totals in the .bpmn file**. Note that a CSV attached in the co-pilot chat goes to the AI provider in full.

---

<sub>Page generated from the editor's help (v1.5.1). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
