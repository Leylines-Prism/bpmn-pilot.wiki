Keep an overview of a few steps, and detail each one in its own diagram.

1. Turn the task into a **Call activity** with **Change element**.
2. In the **Sub-level** group, **+ Create the diagram of this level** creates and links a diagram named after the activity. You can also pick one already saved.
3. The **Open** badge, under the activity, goes down one level. The breadcrumb at the top of the canvas and **↑ Up** take you back.

![The call activity Place the order, with its Open marker, and the Sub-level group of the Process panel: linked diagram Place the order, Open this level and Unlink buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/en-niveaux-lien.webp)

*An activity linked to the diagram that details it.*

![The diagram Place the order open, with the breadcrumb trail at the top of the canvas: Up, Internal purchase, Place the order.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/en-niveaux-fil.webp)

*The breadcrumb trail leads back to the overall process.*

Each level change saves the open diagram to **My diagrams**. An unlinked activity shows a dashed **+ Link** badge, a broken link a red one. The file keeps the linked diagram's name and the standard `calledElement` attribute. You can still move between levels in Presentation mode.

*Online version:*

> [!NOTE]
> To share a map, export each level to .bpmn, under its diagram's name.

*Docker version:*

> [!NOTE]
> A level created from a server diagram goes to the server: the whole map opens from any browser.

---

<sub>Page generated from the editor's help (v1.4.7). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
