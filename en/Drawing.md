## The palette

At the top, the hand , lasso , space and connect tools. Below, the shapes: events, tasks, gateways, sub-processes, data, pools and lanes. , at the bottom, opens the full list of elements, with a search.

<a id="palette-profiles"></a>
## Choose the elements offered (palette profiles)

**Palette**, at the very bottom of the palette, chooses what the palette, the context menu and the **Append element** and **Change element** lists offer:

- **Essential**: start event, task, exclusive gateway, end event. Enough for a first diagram without the rest of the BPMN vocabulary. This is the starting setting.
- **Full**: every BPMN element.
- **Camunda 8**: hides what the Camunda 8 engine does not run (complex gateway, transaction, cancel events), following the compatibility rules of Camunda Modeler. Useful before the [Camunda export](Export-for-Camunda-(8-and-7)).

An orange dot on the button flags a narrowed palette. The profile does not change the diagram: an element already drawn stays as it is, and the AI co-pilot keeps all its tools. The choice is kept in this browser.

![The Elements offered menu opened from the bottom of the palette, with the Full, Essential and Camunda 8 profiles, and next to it the palette narrowed to the Essential profile.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/en-profils-palette.webp)

*Choosing the profile, and the Essential palette with its orange dot.*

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

![Context menu of a selected task: elements to append, connect, change type, color, text, copy style and delete.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/en-menu-contextuel.webp)

*The context menu of a selected task.*

## Change element

The wrench, or the <kbd>R</kbd> key, lists the compatible types: a task becomes a user task, a service task, a call activity, a sub-process. Type a few letters to filter. The icons at the top right add or remove a marker: parallel multi-instance , sequential , loop .

## Undo and redo

**Undo** and **Redo**, at the top left of the canvas, step through your actions and the co-pilot's one at a time. After **Tidy up** or a co-pilot layout, Undo returns to the previous state in one step, and older actions can no longer be undone. Opening a file starts a fresh history.

## Search and zoom

**Search**, or <kbd>Ctrl</kbd>+<kbd>F</kbd>, looks through labels, IDs and documentation. <kbd>Enter</kbd> selects the element found and centers the view. Next to it, **Zoom out** and **Zoom in** change the zoom by one step, the percentage between them opens a slider to set the zoom from 20% to 400%, with a 100% button, and **Fit** shows the whole diagram.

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

**Open minimap**, at the top right of the canvas, shows the whole diagram. Drag the orange frame to move around, or click where you want to go.

![The process in four lanes, with the Sites ready? and Post-checks passed? gateways and their loops.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/en-exemple-lanes.webp)

*Four lanes, two decisions, two loops.*

---

<sub>Page generated from the editor's help (v1.4.7). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
