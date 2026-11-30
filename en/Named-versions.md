A version is a named milestone of a diagram in My diagrams, such as "v1 approved by the business". Open **Versions…** in the **Open** menu, or **Versions** on the row of a diagram in **My diagrams**. Give a name, a note if needed, then **Save a version**. A diagram not yet in My diagrams is saved there first.

- **Compare** opens the Before and after view between the version and the open diagram. **Compare with** picks another version instead: the older one shows on the left.
- **Restore** brings the diagram back to the version. Its current state is kept first as a "Before restoring" version, and <kbd>Ctrl</kbd>+<kbd>Z</kbd> undoes the restore of the open diagram.
- **Download** gives the version's .bpmn. **Rename** and **Delete** only touch the version, never the diagram. Deleting a diagram deletes its versions.

On a [multi-level map](Multi-level-map-(call-activity)), the **Whole map** box saves the same version on every level at once. Restoring that version brings the whole map back to that day. The [project pack](Open,-import,-export-(XML,-SVG,-PNG,-PDF,-draw.io)#project-pack) carries the versions of each level and gives them back when it is reopened.

![Versions window of the Internal purchase diagram: Version name and Note fields, Whole map box, and two versions, one of them saved on the whole map.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/en-versions.webp)

*Two milestones, one of them on the whole map.*

*Online version:*

> [!NOTE]
> Versions live in your browser, like My diagrams, 100 at most per diagram: see [Where your work lives](Where-your-work-lives-(browser-storage)). The window shows the space used.

*Docker version:*

> [!NOTE]
> Versions live with their diagram: in your browser, or on the server for a server diagram, in the hidden `.versions` folder. 100 at most per diagram.

An agent connected through MCP can also set a milestone before a rework (`save_version` tool) and read the list (`list_versions`). It never restores a version: that decision is yours.

---

<sub>Page generated from the editor's help (v1.5.0). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
