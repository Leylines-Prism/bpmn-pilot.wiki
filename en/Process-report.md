The report turns the diagram into a document readable without a BPMN tool, and into a modeling review. In the Expert menu, under the Process report heading, **PDF**, **Markdown** or **Word**. It contains:

- key figures and the diagram, with each element at issue circled;
- findings: **Error** in red, **Warning** in orange, **To complete** in yellow, with their source;
- improvement areas by priority, and [goals](Simulation-and-heatmap#process-goals) met or not;
- after a simulation, the heatmap and its figures, and the instances blocked on a merge;
- the seven [checks](Review,-checks-and-traceability), the [decision tables](Decision-tables-(DMN)), activities by lane and the full sequence.

It flags what is missing: gateways without a question, flows without an answer, activities without documentation. It grows with what you fill in, such as the [process identity](Risks,-controls-and-requirements-(compliance)#process-identity), RACI, AI potential and risks. The Word document can be restyled in your organization's colors.

**Co-pilot analysis** asks it for a reading of the process: it runs 100 instances, reads the report and saves a summary (bottlenecks, rare paths, risks, ideas), linked to the elements. The analysis is kept in the .bpmn file, and the report shows it signed with the model and date, for review. It warns you if the diagram changed since.

![The process report in PDF from the Expert menu, then its four pages](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/docs/process-report.gif)

*From the Expert menu, then the four pages of the PDF.*

![First page of the process report: key figures, diagram with elements outlined in color, and table of findings in orange and yellow.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-process-report.webp)

*First page of the report: key figures, annotated diagram and findings.*

---

<sub>Page generated from the editor's help (v1.5.2). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
