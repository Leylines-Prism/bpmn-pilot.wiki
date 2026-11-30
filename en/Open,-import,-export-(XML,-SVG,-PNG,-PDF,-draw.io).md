## Open

**Open** reads a .bpmn, .xml or encrypted file, a [project pack](Open,-import,-export-(XML,-SVG,-PNG,-PDF,-draw.io)#project-pack) (.zip), a table of steps, a workshop grid, a Mermaid flowchart, a draw.io file or a [PNG or SVG image exported by BPMN Pilot](Open,-import,-export-(XML,-SVG,-PNG,-PDF,-draw.io)#editable-images), picked or dropped on the page. **Paste XML…**, in the same menu, takes BPMN XML copied from another tool or from an AI answer. Files from Camunda, Bizagi or Signavio are read, and their layout is computed if they lack one. What is specific to BPMN-Pilot (probabilities, sub-levels, AI agent steps…) is ignored without error by other tools and kept when they save the file again. If the open diagram is not empty, you confirm before it is replaced.

<a id="from-table"></a>
## Create from a table (no AI)

**From a table…** turns a list of steps into a diagram. Paste the rows copied from Excel, header included, or pick a .csv, .tsv or .xlsx file. Nothing leaves the page. The rows show as a grid, as in a spreadsheet: column letters, row numbers, headers on the first row. Every cell can be edited, and rows pasted into a cell spread out from it, adding the rows needed. To type more rows, **Add rows** adds ten, and <kbd>Enter</kbd> on the last row adds one. A preview counts steps, links, decisions and lanes, and flags errors before creating anything.

| Column | Content |
| --- | --- |
| ID | The step identifier. Without this column, the rows follow one another in order. |
| Description | The step label, the only required column. A label ending with "?" becomes a decision. |
| Next step ID | The IDs of the next steps, comma-separated. Several IDs after a decision give its branches. |
| Connector label | The labels of the outgoing flows, in the same order ("Yes,No"). |
| Shape type | Start, End, Decision, Parallel, User, Service, Manual, Send, Receive, Timer, Subprocess… Empty: a task. |
| Function | The role or department: one lane per value. |
| Assigned to, Systems, Accountable, Consulted, Informed, Notes | Optional: they fill the [fields of the same name](Process-panel#responsibilities) and the documentation of the activity. |
| Risks, Controls, Requirements | Optional, for [Expert mode](Risks,-controls-and-requirements-(compliance)): several values in one cell, separated by semicolons or line breaks. |

Visio Data Visualizer headers and What / Who / How columns are recognized. **Template (.xlsx)** gives a workbook to fill in. The editor adds the missing start, end and joins.

![Create a process from a table window: six rows pasted from Excel, shown as a grid with the columns ID, Description, Next step ID, Connector label, Shape type and Function, and the preview: 6 steps, 6 links, 1 decision, 4 lanes.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-depuis-tableau.webp)

*Six rows pasted from Excel, and the preview before creation.*

<a id="roles-grid"></a>
## Roles × tasks grid (workshop)

**Roles × tasks grid…**: roles in columns, tasks in rows. Click the cell of the role that does each task. A task ending with "?" becomes a decision. **Continue in the table…** moves to the previous window to add branches or types.

![Roles × tasks grid window: three roles in columns (Employee, Manager, Accounting) and four tasks, each checked in the column of its role, including the decision Approve?.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-grille-roles.webp)

*Four tasks shared between three roles, including a decision.*

<a id="from-mermaid"></a>
## Create from Mermaid (no AI)

**From Mermaid…** converts a [Mermaid](https://mermaid.js.org/syntax/flowchart.html) flowchart (`flowchart` or `graph`) into a BPMN process, laid out automatically. Paste the text, or pick a .mmd, .mermaid or .md file (first ````mermaid` block). Nothing leaves the page. A preview counts the elements and lists line by line what is ignored. Mermaid text pasted into **Paste XML…**, or a .mmd file dropped on the page, opens the same window.

<table><thead><tr><th>Mermaid</th><th>BPMN</th></tr></thead><tbody><tr><td><code>A[text]</code>, <code>A(text)</code> and shapes without an equivalent</td><td>Task</td></tr><tr><td><code>A{text}</code></td><td>Exclusive gateway. The labels of its outgoing links (<code>-->|yes|</code> or <code>-- yes --></code>) become the branch conditions</td></tr><tr><td><code>A((text))</code>, <code>A([text])</code></td><td>Start event without incoming link, end event without outgoing link, intermediate event otherwise</td></tr><tr><td><code>A(((text)))</code></td><td>End event</td></tr><tr><td><code>A[[text]]</code></td><td>Call activity, to link later to a <a href="Multi-level-map-(call-activity)">sub-level</a></td></tr><tr><td><code>A[(text)]</code>, <code>A[/text/]</code></td><td>Data store, data object, linked to the task by an association</td></tr><tr><td><code>@{ shape: fork }</code>, <code>@{ shape: delay }</code>, <code>@{ shape: comment }</code></td><td>Parallel gateway, timer event, annotation</td></tr><tr><td><code>subgraph Sales … end</code></td><td>One lane per subgraph, or an expanded subprocess if you tick <strong>Subgraphs are steps</strong></td></tr></tbody></table>

A step with several outgoing links gets a gateway: exclusive if the links are labelled, parallel otherwise. Missing starts, ends and joins are added. Styles, clicks and the direction are ignored. Mermaid expresses neither pools, nor messages, nor task types: complete them by hand or with the [AI co-pilot](AI-co-pilot). Other Mermaid diagrams (sequence, state…) are rejected.

With the [Flowchart](Drawing#flowchart) profile, each Mermaid shape becomes the matching flowchart shape and stays a step of the flow: `([text])` a start or an end, `{text}` a decision, `[/text/]` an input / output, `[(text)]` a database, `[[text]]` a subroutine, `{{text}}` a preparation, `@{ shape: doc }` a document, `@{ shape: sl-rect }` a manual input. No gateway is added.

![Create a process from Mermaid window: a flowchart with two subgraphs Sales and Warehouse, a decision In stock? and a data store, and the preview: 3 tasks, 2 gateways, 2 events, 1 data item, 2 lanes.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-depuis-mermaid.webp)

*The example flowchart, and the preview before creation.*

![The process created: two lanes Sales and Warehouse, the event Order received, the gateway In stock? with its yes and no branches, the call activity Order from the supplier, a join, the tasks Pack the order and Ship, the Inventory store and the end Delivered.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-mermaid-resultat.webp)

*The diagram created and laid out, ready to complete.*

<a id="from-drawio"></a>
## Open a draw.io file (diagrams.net)

**From draw.io…** opens a .drawio file, or an .xml saved by draw.io, compressed or not. draw.io XML pasted in **Paste XML…** is read too. Nothing leaves the page. Everything keeps its position and text.

- **Drawn with the draw.io BPMN 2.0 palette**: the file becomes a real BPMN diagram. Each shape gets its BPMN element, drawn with BPMN Pilot's symbols: events and their trigger (message, timer, error, signal…), events attached to a task, exclusive, parallel, inclusive, complex and event-based gateways, typed tasks (user, service, manual…), expanded sub-processes with their content, call activities, loops and multi-instances, data objects and data stores. Pools and their lanes become BPMN participants and lanes, arrows between two pools become message flows, and default and conditional flow markers are kept. Other flowchart shapes (document, database…) stay flowchart shapes.
- **Flowchart** (no BPMN shape): shapes become [flowchart](Drawing#flowchart) shapes, arrows become flows, with their label, and swimlanes become BPMN lanes. A shape with no match becomes a step. The diagram opens with the Flowchart profile.

Only the first page is read. An arrow that does not connect two shapes is left out, and the status bar says so.

![A draw.io file opened in BPMN Pilot: the Customer request pool and its Sales and Workshop lanes, with Start, Receive the request, the decision Custom made?, Quote, Manufacture, Stock and End, at the positions of the original file.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-depuis-drawio.webp)

*A draw.io flowchart with two lanes, opened as is.*

![A file drawn with the draw.io BPMN palette, opened in BPMN Pilot: the Shop pool and its Sales and Warehouse lanes, a message start, a user task with an attached timer, an exclusive gateway with its default flow, a parallel gateway, an expanded sub-process, a data collection and a message flow from the Customer pool.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-drawio-bpmn.webp)

*A process drawn with the draw.io BPMN palette: each shape becomes the matching BPMN element.*

<a id="compare"></a>
## Compare two versions (diff)

**Compare with a file…**, or **Before / after** on the co-pilot pill, shows the old version on the left and the open one on the right. Green for added, red for removed, orange for changed, blue (on request) for what only moved. A click in the list centers both views on the element.

![Before and after window: the diagram before the co-pilot on the left, the current diagram on the right, with an added element in green, a removed one in red, a changed one in orange, and the list of differences.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-avant-apres.webp)

*The Before and after window, opened from the co-pilot's pill.*

## Export

| Format | Use it to |
| --- | --- |
| File export: .bpmn | Keep the diagram, reopen it here or in another BPMN tool |
| File export: .xml | The same content, for tools that expect the .xml extension |
| File export: .drawio | Carry on in draw.io: BPMN elements take the shapes of the draw.io BPMN 2.0 palette, with their markers (event, gateway and task type, loops). Flowchart shapes, pools, lanes, texts, colors and flow paths are kept |
| File export: Encrypted… | Send a sensitive process: the file is encrypted with a password (see below) |
| BPMN for Camunda: 8 or 7 | In Expert mode: a file ready for the engine, see [Export for Camunda](Export-for-Camunda-(8-and-7)) |
| Diagram export: SVG | A sharp image at any size, for the web or a drawing program. It reopens for editing (see [below](Open,-import,-export-(XML,-SVG,-PNG,-PDF,-draw.io)#editable-images)) |
| Diagram export: PNG | An image to paste into a document, an email or a slide. It reopens too |
| Diagram export: PDF | Send or archive the diagram |
| Procedure sheets (PDF, Markdown or Word) | One sheet per activity, in the order of the flow, with its documentation, assignee, systems and RACI (see [Documenting elements](Documenting-elements)). The Word document can then be edited like any other. |
| Documentation page (HTML) | A single page, to open in any browser: the diagram, where a click on an element opens its sheet, then all the sheets (see [below](Open,-import,-export-(XML,-SVG,-PNG,-PDF,-draw.io)#documentation-page)) |
| RACI matrix (Excel) | A workbook: one row per activity, one column per role, and the letters R, A, C, I (see [Responsibilities](Process-panel#responsibilities)) |
| User stories (Markdown) | In Expert mode: the user stories and acceptance criteria of each activity, see [User stories](User-stories-and-acceptance-criteria) |
| Code to copy: XML… | Copy the code to paste it elsewhere, or download it |
| Code to copy: Mermaid… | The diagram as a Mermaid flowchart, to paste into a README or a wiki that displays Mermaid (GitHub, GitLab…). **Copy for a README** wraps it in a ````mermaid` block. Positions, colors and detailed types have no equivalent |
| Print… | Print the diagram alone, without the editor around it: it fits on one page, and the orientation follows its shape |

![Export menu open in Expert mode: Destination, File export in .bpmn, encrypted, .xml, .drawio or link, BPMN for Camunda 8 and 7, Diagram export in SVG, PNG or PDF, Procedure sheets in PDF, Markdown and Word, Project pack, Documentation page (HTML), RACI matrix (Excel), User stories (Markdown), Code to copy in XML or Mermaid, Print.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-menu-exporter.webp)

*The Export menu, in Expert mode.*

*Online version:*

In the Docker version, the menu starts with a **Destination**: download, server or both.

*Docker version:*

The menu starts with a **Destination**: **Download**, **Server** (see [Your files in the Docker version](Docker-version-and-its-MCP-server)) or **Both**. Your browser remembers the choice.

The [process report](Process-report) and .dmn files are in the [Expert mode](Turn-on-Expert-mode) part.

<a id="editable-images"></a>
## Images that reopen (editable PNG and SVG)

Like draw.io's, the SVG and PNG images exported carry the full .bpmn file: **Open** reopens them as a diagram, ready to edit. Anywhere else, the image displays as usual. The diagram sits in a text chunk of the PNG and in the metadata of the SVG: an image edited or recompressed by another program may lose it. An image without it is refused with a message.

<a id="documentation-page"></a>
## Documentation page (HTML)

**Documentation page (HTML)** produces a single .html file, readable without BPMN-Pilot and offline: attach it to an email or put it on an intranet. A click on an element of the diagram opens its sheet. All the sheets follow, in flow order. The page loads nothing from outside and prints with its sheets.

![Documentation page open in a browser: the title Internal purchase, the diagram, the task Check the budget highlighted and its sheet on the right with its lane, what comes before and next, its documentation and its user stories.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-page-documentation.webp)

*The documentation page, with the sheet of Check the budget open.*

## Exports asked of the AI

"Export the diagram to PDF": the co-pilot or an MCP agent produces the same file as the menu, including process report, procedure sheets, documentation page, RACI matrix, user stories, decisions (.dmn) and BPMN for Camunda 8 or 7, even with the module off. An agent can ask for the document in English or French. Only the encrypted file stays manual: the password never goes through the AI. It only downloads after a click on **Download**, in the banner at the bottom of the canvas.

![Banner at the bottom of the canvas: AI exported Leave request.pdf, with a Download button and a cross to close it.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-export-ia.webp)

*The banner that follows an export asked of the AI.*

*Docker version:*

The file also lands in the server's exports folder, without overwriting an existing file.

<a id="encrypted-file"></a>
## Encrypted file (AES-256)

**Encrypted…**, under **File export**, asks for a password of at least 8 characters and downloads a .bpmn.enc file encrypted in your browser (AES-256-GCM, PBKDF2-SHA-256 key, 600,000 iterations). The password is stored nowhere: lose it, and the file is lost. Send it through another channel. Only BPMN-Pilot reopens this file, without keeping it in autosave.

![Encrypted .bpmn file window: explanation of the encryption, Password and Confirm the password fields, Cancel and Encrypt and save buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-mot-de-passe.webp)

*The password window, before saving.*

<a id="share-link"></a>
## Share link

**Link…**, under **File export**, makes an address that opens the diagram in BPMN-Pilot, with everything the .bpmn carries: properties, documentation, decisions, forms, goals, colors. The diagram is compressed into the part of the address after the `#`, which your browser never sends to the server, nor to the audience measurement. Nothing is stored online: the link *is* the diagram.

- **Read-only** opens the diagram in Presentation mode: nothing changes by mistake. Esc or the cross switches to editing. This choice travels in the link, encrypted with it when it has a password.
- **Protect with a password** encrypts the link like an [encrypted file](Open,-import,-export-(XML,-SVG,-PNG,-PDF,-draw.io)#encrypted-file) (AES-256-GCM). Send the password through another channel. A diagram opened from a protected link is not kept in autosave.
- A 30-element example makes a link of about 2,000 characters. Beyond 8,000, some messaging apps cut links; beyond 32,000, the window suggests the .bpmn file.
- When the link opens, a confirmation comes before an open diagram is replaced, then the address is cleaned. Linked sub-levels do not follow: for a whole map, send the [project pack](Open,-import,-export-(XML,-SVG,-PNG,-PDF,-draw.io)#project-pack).
- An agent connected over MCP makes the same link with the `get_share_link` tool, read-only or with a password if you ask it to.

![Share link window: explanation, Read-only and Protect with a password checked, password fields, Encrypt the link button, the encrypted link and its length, Share and Copy the link buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-lien-de-partage.webp)

*A read-only link protected by a password.*

<a id="project-pack"></a>
## Project pack (.zip)

**Project pack (.zip)…** gathers in one archive the open diagram and every level of its [map](Multi-level-map-(call-activity)), from the top one, following the linked call activities. The rest of My diagrams stays out. Each level has its folder (`01 Sales`, `02 Delivery`…) with its .bpmn and, as you choose: its [named versions](Named-versions) (in `versions/`), decisions (.dmn) and forms (.form), SVG image, diagram PDF, HTML documentation page, procedure sheets (PDF, Word, Markdown) and, in expert mode, process report. A `README.md` gives the tree and the list of files.

To make the documents, each level goes through the canvas in turn, then the open diagram comes back: **Undo** starts again from there. **Open** reopens the pack: its diagrams join My diagrams with their versions, the links between levels are restored and the top level opens.

![Project pack window: three levels as a tree, Sales, Delivery and Orders, then the documents to include for each level, and the Create the pack button.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-pack-du-projet.webp)

*Three levels and the documents to include.*

## Print

**Print…** prints the diagram alone on one page, landscape or portrait depending on its shape. For a very long process, prefer PDF or SVG.

---

<sub>Page generated from the editor's help (v1.5.1). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
