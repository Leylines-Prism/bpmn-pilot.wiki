Every element has a **Documentation** field, saved in the .bpmn file. The field's **Open pop-up editor** button, or the element's blue badge, opens the writing window.

## The documentation window

- **Write**, **Side by side** or **Preview**, as you like. The text saves as you type.
- The toolbar adds bold, italic, heading, lists and link (<kbd>Ctrl</kbd>+<kbd>B</kbd>, <kbd>I</kbd>, <kbd>K</kbd>).
- **Template ▾** inserts headings suited to the type: goal, actors, inputs and outputs for an activity, one line per branch for a gateway. Picking another template removes the headings left empty and keeps what you wrote.
- **Dictate** transcribes your voice on your device, without sending anything. While it listens, the button turns red and a level meter shows the microphone level and its name: if it stays flat, no sound arrives. If your voice is heard but no text comes back, a message says so after a few seconds.
- **Write with the co-pilot** drafts a first version from the diagram, writing "to be confirmed" where it does not know.

![Documentation window of the Approve in committee task, Side by side view: Markdown on the left with the headings Purpose, Actors, Inputs, Outputs, Rules, References, formatted preview on the right. At the top, the formatting bar, Template, the microphone button and Write with the co-pilot.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-documentation.webp)

*The documentation window, Side by side view.*

![Toolbar of the documentation window during dictation: the microphone button in red, then the microphone level meter and its name.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-dictee.webp)

*While dictating: the red button and the microphone level.*

| You type | You get |
| --- | --- |
| `## Rules` | A heading (`#` to `######`) |
| `**48 h**`, `*urgent*` | Bold, italic |
| `- Policyholder`, `1. Check` | Bulleted list, numbered list (two spaces in front for a sub-list) |
| `[Procedure](https://example.com)` | A link. Only https, http and mailto addresses are kept |
| `> Note`, ``code`` | A quote, code |

Other BPMN tools show this Markdown as is, and it stays readable.

## Spotting and finding documentation

A blue badge marks each documented element. Hovering it shows a preview. In Expert mode, a dashed badge marks activities that have none. **Search**, or <kbd>Ctrl</kbd>+<kbd>F</kbd>, also searches the documentation.

![The purchase process with a blue marker on each documented element, and the preview of the documentation of Approve in committee when hovering its marker.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-doc-pastilles.webp)

*The markers, and the preview on hover.*

## Using the documentation

- In [Presentation](Presenting) mode, a click on an element shows its sheet.
- **Export**, then **Procedure sheets** in PDF, Markdown or Word: one sheet per activity in flow order, with assignee, systems, RACI and documentation. An activity without documentation is marked "to complete".
- The [process report](Process-report), the AI co-pilot and MCP agents use it too.

![The purchase process in Presentation mode, with the sheet of the Approve in committee task open on the right: purpose, actors, inputs, outputs, rules and references.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-doc-presentation.webp)

*The sheet of an activity, in Presentation mode.*

---

<sub>Page generated from the editor's help (v1.5.2). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
