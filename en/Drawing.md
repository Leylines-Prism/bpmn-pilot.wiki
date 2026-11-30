## The palette

At the top, the hand , lasso , space and connect tools. Below, the shapes: events, tasks, gateways, sub-processes, data, pools and lanes. , at the bottom, opens the full list of elements, with a search.

<a id="palette-profiles"></a>
## Choose the elements offered (palette profiles)

**Palette**, at the very bottom of the palette, chooses what the palette, the context menu and the **Append element** and **Change element** lists offer:

- **Essential**: start event, task, exclusive gateway, end event. Enough for a first diagram without the rest of the BPMN vocabulary. This is the starting setting.
- **Flowchart**: the shapes of a classic flowchart, drawn on BPMN elements. See [Draw a flowchart](Drawing#flowchart).
- **Full**: every BPMN element.
- **Camunda 8**: hides what the Camunda 8 engine does not run (complex gateway, transaction, cancel events), following the compatibility rules of Camunda Modeler. Useful before the [Camunda export](Export-for-Camunda-(8-and-7)).

An orange dot on the button flags a narrowed palette. The profile does not change the diagram: an element already drawn stays as it is, and the AI co-pilot keeps all its tools. The choice is kept in your browser.

![The Elements offered menu opened from the bottom of the palette, with the Essential, Flowchart (checked), Full and Camunda 8 profiles, above the palette of the Flowchart profile.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-profils-palette.webp)

*Choosing the profile, and the Flowchart palette with its orange dot.*

<a id="flowchart"></a>
## Draw a flowchart

The **Flowchart** profile offers the symbols of a program flowchart, after the ISO 5807 standard, redrawn for BPMN Pilot. Each shape stays a BPMN element marked with its shape: the file stays valid BPMN, and another BPMN tool shows the original element. Flows, tidying, checks, the AI co-pilot and exports work as for a process.

| Shape | Use | BPMN element |
| --- | --- | --- |
| Start, End (terminator) | Entry and exit of the flowchart | Start or end event |
| Step | An action | Task |
| Decision | A question, with its text inside the diamond; the arrows leaving it carry the answers | Exclusive gateway |
| Input / output | Data received or produced | Task |
| Document | A document produced or read | Task |
| Database | A database read or write | Task |
| Manual input | Data typed on a keyboard | Task |
| Preparation | A setting or an initialisation | Task |
| Subroutine | A procedure detailed elsewhere, to link to a [sub-level](Multi-level-map-(call-activity)) | Call activity |
| Free text | A comment without a frame (dotted on screen while empty, never exported) | Annotation |

The context pad of a shape appends a step, a decision or an end, already connected. **… Append another shape** opens the list of the other shapes. **Change element** switches to another shape in the same place, or back to the BPMN look. The text of a start, an end or a decision is typed inside the shape. Every shape resizes with the handles of its selection, and its text follows the new size; BPMN elements keep their usual size. Several arrows may reach the same step: the checks do not report it in this profile. A file holding flowchart shapes opens in this profile.

Ask the [AI co-pilot](AI-co-pilot) or an MCP agent for "a flowchart": it gives their shape to the elements it adds.

![An order handling flowchart: Start, Order received (input / output), Enter the order (manual input), the decision In stock? with its Yes and No branches, Delivery note (document), Ship the parcel, Stock database, End, and on the No branch the subroutine Order from supplier and the preparation Book a dock, which loops back to the decision. On the left, the palette of the Flowchart profile; next to the selected shape, its context pad.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-logigramme.webp)

*A flowchart, the palette of the profile and the context pad of a shape.*

## The context menu

It appears next to the selected element. For a task:

- append an end, a gateway, a task or an intermediate event on the right, already connected.
- **Add text annotation** places a connected comment.
- **Append element** opens the list of everything that can follow.
- **Connect to other element**, then a click on the target, draws a flow.
- **Change element** changes the type without redrawing.
- **Delete** removes the element and its flows.
- **Set color** and **Text formatting**: see [Colors and text](Colors-and-text).
- **Copy style** remembers fill, stroke, font and text color. **Paste style** applies them to the selection.

![Context menu of a selected task: elements to append, connect, change type, color, text, copy style and delete.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-menu-contextuel.webp)

*The context menu of a selected task.*

<a id="multiple-selection"></a>
## Several elements at once (multiple selection)

The lasso tool, or the <kbd>L</kbd> key, draws a frame: everything that fits entirely inside is selected, flows included. Without a tool, dragging on the background with <kbd>Shift</kbd> held does the same. <kbd>Shift</kbd>+click adds or removes an element, <kbd>Ctrl</kbd>+<kbd>A</kbd> takes everything. The selection moves as one block, with the mouse or the arrow keys. The context menu then offers delete, color, text formatting, pasting a copied style and alignment.

**Align elements** lines up left edges, centers or right edges, then tops, middles or bottoms. It also spaces elements evenly, from three upwards. To straighten a row, pick **Align elements middle**; for a column, **Align elements center**. A greyed-out option would stack elements on top of each other, or move an element out of its pool or sub-process: its tooltip says why. Lanes are not aligned: they follow their pool. **Undo** goes back to the previous state in one step.

![Four elements in a row selected with the lasso, and the Align elements menu: align left, center and right are greyed out, the other options remain available.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-aligner.webp)

*A row selected with the lasso: the options that would stack it are greyed out.*

## Change element

The wrench, or the <kbd>R</kbd> key, lists the compatible types: a task becomes a user task, a service task, a call activity, a sub-process. Type a few letters to filter. The icons at the top right add or remove a marker: parallel multi-instance , sequential , loop .

## Undo and redo

**Undo** and **Redo**, at the top left of the canvas, above the palette, step through your actions and the co-pilot's one at a time. After **Tidy up** or a co-pilot layout, Undo returns to the previous state in one step, and older actions can no longer be undone. Opening a file starts a fresh history.

## Search and zoom

**Search**, or <kbd>Ctrl</kbd>+<kbd>F</kbd>, looks through labels, IDs and documentation. <kbd>Enter</kbd> selects the element found and centers the view. Search and Map sit to the right of the palette, under the zoom. The zoom follows Undo and Redo: **Zoom out** and **Zoom in** change the zoom by one step, the percentage between them opens a slider to set the zoom from 20% to 400%, with a 100% button, and **Fit** shows the whole diagram.

**Map**, next to Search, unfolds the tree of the diagram, all levels: processes and participants, subprocesses, activities linked to a sub-level, tasks linked to a decision table. A click opens the item; the level shown is marked. Also in the Presentation mode bar.

The tree has no names of its own: each line shows the name typed on the block, by double-click or in the properties panel. To rename a line, rename the block.

- Process or participant: the participant's **Name** field, else **Process name** (process panel, with nothing selected). Without a name: "Main process".
- Subprocess: its **Name** field. Without a name: "Subprocess".
- Activity linked to a sub-level: its **Name** field, then, after an arrow, the **Linked diagram** of the **Sub-level** group, that is the file's name in **My diagrams**, when the two differ.
- Task linked to a decision table: its **Name** field, else the identifier of the **Linked decision** (**Decision table (DMN)** group).

## Keyboard shortcuts

On a Mac, <kbd>Cmd</kbd> replaces <kbd>Ctrl</kbd>.

| Key | Action |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd>, <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Undo, redo |
| <kbd>Ctrl</kbd>+<kbd>C</kbd>, <kbd>Ctrl</kbd>+<kbd>V</kbd> | Copy, paste, also between browser tabs |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> | Copy the selection as an image, to paste into a document or a slide |
| <kbd>Delete</kbd> | Delete the selection |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | Select all |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Find an element by name |
| <kbd>E</kbd> | Edit the label of the selected element |
| <kbd>A</kbd>, <kbd>N</kbd> | Append an element after the selection, create an element |
| <kbd>R</kbd> | Change the element's type |
| <kbd>H</kbd>, <kbd>L</kbd>, <kbd>S</kbd>, <kbd>C</kbd> | Hand, lasso, space and connect tools |
| <kbd>Ctrl</kbd>+scroll, <kbd>Ctrl</kbd>+<kbd>+</kbd>, <kbd>Ctrl</kbd>+<kbd>−</kbd> | Zoom in, zoom out |
| <kbd>Ctrl</kbd>+<kbd>0</kbd> | Back to 100% zoom |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Update the saved entry in **My diagrams** |

## The minimap

**Open minimap**, at the top right of the canvas, shows the whole diagram, centered on the current view and its zoom. Drag the orange frame to move around, or click where you want to go. On a narrow canvas, this button and **Presentation** show only their icon; their name stays in the tooltip.

![The process in four lanes, with the Sites ready? and Post-checks passed? gateways and their loops.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-exemple-lanes.webp)

*Four lanes, two decisions, two loops.*

---

<sub>Page generated from the editor's help (v1.5.1). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
