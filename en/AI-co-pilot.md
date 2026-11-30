**AI co-pilot** opens a chat. Describe the process, and the co-pilot draws it in the editor. It also edits the open diagram, colors it, tidies it up and checks it. Everything can be retouched by hand afterwards.

![The AI co-pilot draws an online order process with two pools and four lanes](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/docs/demo.gif)

*A request in plain language, and the diagram builds itself in the editor.*

*Online version:*

It works with your API key, entered in **Options**, or with your own AI agent through MCP (see below).

<a id="active-ai"></a>
## API key or MCP agent: one AI at a time

The **AI co-pilot** works in two ways, picked at the top of its panel, on the **Works with** line:

- **API key**: an AI model called with your key (or the server models). You write in the panel.
- **MCP agent**: your own AI agent, installed on your computer, works on the diagram through MCP. You talk to it in its own window; the panel then shows the connection state ("MCP: ready", then the agent's name) and, on a click, the steps to connect it.

Only one way acts at a time: with the agent, the panel's chat and the co-pilot functions of the Expert menu are turned off; with the API key, the agent gets a message asking it to have this choice changed. Two AIs therefore never edit the diagram at the same time. Your browser remembers the choice.

*Online version:*

Default: **API key**. Turning on **Local agent** in the connection window switches to the agent.

*Docker version:*

Default: **MCP agent**. With the [headless mode](Docker-version-and-its-MCP-server#without-browser), picking **API key** in your tab sends the agent to the invisible tab: the co-pilot works on your diagram, the agent on its own, saved in **My diagrams**.

![AI co-pilot panel, Works with line: API key or MCP agent. MCP agent is picked: the panel explains that the agent works from its own window and shows the MCP state: Claude Code.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-ia-active.webp)

*MCP agent picked: the panel shows the connected agent.*

## 1. Choose an LLM provider

*Online version:*

Open **Options** and choose a provider, with your own API key:

*Docker version:*

Open **Options**. By default, **Server models** is the only choice, those the administrator set in the compose variables: entering keys in the browser is turned off, and the server refuses any key sent by a page. There is nothing to enter: select the model. The administrator can turn key entry on with `BROWSER_KEYS=on`. The server then only reaches public providers over HTTPS: a model server on the local network or in another container (Ollama, LiteLLM, vLLM) is declared by its name and port in `RELAY_ENDPOINTS`, for example `ollama:11434`.

![Co-pilot options window: Provider Server models, greyed out, with the note that API keys are provided by the server and entering keys in the browser is turned off, then the choice of the Claude Opus 5.5 model.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-options-cles-serveur.webp)

*Options when the server provides the keys.*

Without a key on the server, choose a provider and paste your API key:

| Provider | What to know |
| --- | --- |
| Anthropic (Claude) | The simplest in this version: create a key at [console.anthropic.com](https://console.anthropic.com). Claude models also read images and PDFs. |
| OpenAI | Create a key at [platform.openai.com](https://platform.openai.com). OpenAI does not always accept calls made from a web page: if "Test" fails, this provider will not work here. |
| Mistral | Create a key at [console.mistral.ai](https://console.mistral.ai). Calls go straight from this page. For processing in the European Union, change the address to `https://api.eu.mistral.ai/v1` (billed 10% more). Mistral Large and Mistral Small also read images. PDFs go through Mistral's document API: this has not been checked with a real key yet, feedback welcome. |
| xAI (Grok) | Create a key at [console.x.ai](https://console.x.ai). Calls go straight from this page. Grok reads PNG and JPEG images, not PDF files. Its models always think before answering, which makes them slower. |
| Ollama | Free models, on your own computer. Ollama must be started with the `OLLAMA_ORIGINS` variable set to this site's address (Options gives you the exact value). Pick a model that supports tool calls. |
| OpenAI-compatible | LiteLLM, LM Studio, vLLM… The server must use https (or localhost) and allow this site's address in its CORS setting. |
| Anthropic (Claude) | Create a key at [console.anthropic.com](https://console.anthropic.com). Claude models also read images and PDFs. |
| OpenAI | Create a key at [platform.openai.com](https://platform.openai.com). |
| Mistral | Create a key at [console.mistral.ai](https://console.mistral.ai). For processing in the European Union, change the address to `https://api.eu.mistral.ai/v1` (billed 10% more). Mistral Large and Mistral Small also read images. PDFs go through Mistral's document API: this has not been checked with a real key yet, feedback welcome. |
| xAI (Grok) | Create a key at [console.x.ai](https://console.x.ai). Grok reads PNG and JPEG images, not PDF files. Its models always think before answering, which makes them slower. |
| Ollama | Free models, on your own machine. Enter its address as the server sees it: if it runs in Docker, try `http://host.docker.internal:11434/v1`. Pick a model that supports tool calls. |
| OpenAI-compatible | LiteLLM, LM Studio, vLLM… Enter the address as the server sees it. |

Paste the key, click **Test**, then pick the model in the list that fills in. Switching providers keeps the other keys.

![Co-pilot options window with the Mistral provider chosen: address, empty API key, models, Test and List models buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-options.webp)

*Co-pilot options: Mistral chosen, waiting for the key.*

## 2. Describe the process

Write as you would to a colleague: who does what, in what order, with which decisions.

> [!NOTE]
> "Draw the handling of an expense claim. The employee enters it, their manager approves or rejects it. Above €500, accounting approves it too. Once approved, it is refunded within 5 days. One lane per actor."

Then ask for changes ("add a reminder if the manager does not answer within 3 days"), or make them yourself. <kbd>Ctrl</kbd>+<kbd>Enter</kbd> sends, **Stop** interrupts, **New chat** starts over without touching the diagram.

Under the input, **AI-model tokens** gives the total for the current conversation (not to be confused with the tokens of the simulation), split into input (what the model reads: request, history, tool results, attachments) and output (what it writes, reasoning included). The figures are those the provider returns with each call, request critique and review included: enough to follow what your account uses. Hovering shows the share read from the cache. A server that does not return these figures shows "not reported". The count starts over with a new chat.

![Bottom of the co-pilot panel: destination line, input box, Send button, and below it, on the right: AI-model tokens: 17,432 in, 277 out.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-ia-jetons.webp)

*The AI-model tokens used by the conversation, under the input.*

To read more comfortably, **Widen**, at the top of the panel, stretches it to two thirds of the screen; another click brings back its width. **Detach** opens it in a window of its own, to put on a second screen: it stays linked to the diagram, and closing it brings the panel back. Detach exists only in Chrome and Edge (Document Picture-in-Picture); elsewhere, the button does not appear.

**Dictate** transcribes your voice into the input box, on your device: nothing leaves before **Send**. Chrome or Edge 139, or Firefox 160, on a computer; elsewhere, the button does not appear. While it listens, the button turns red, and a level meter shows the level and the name of the microphone, computed in the page.

For a long message, **Expand the input** opens the **Message to the co-pilot** window. It keeps the paper clip and the microphone of the input: the attached files are the same as under the input, and dictation adds to the text of the window, with the level meter next to the microphone while it listens. **Insert text from a file…** pours the text of a document into the message, to trim it before sending; attaching the file sends it as it is. Ctrl+Enter sends.

![Message to the co-pilot window: the request, two attached files (an image and a text file), then the Attach, Dictate, Insert text from a file… buttons, the character count, Close and Send.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-message-copilote.webp)

*The Message to the co-pilot window, with its attached files.*

## 3. Start from a file

Paste, drop or attach with the paperclip a whiteboard photo, a procedure, a spreadsheet or emails, up to five files per message.

- **Images and PDFs** go to the model as they are. Claude reads both. Elsewhere it depends on the provider and model, and the co-pilot says so if it cannot read them.
- **Word, Excel, PowerPoint, OpenDocument, text, CSV, .eml emails** are read in your browser: only their text is sent. Images, SmartArt and speaker notes are skipped. For a process drawn as a picture, attach a screenshot instead.

A message holds up to 100,000 characters, files included.

## 4. Color and format

> [!NOTE]
> "One color per actor, in pale tones. The rejection path in red, and accounting's tasks in bold."

![Expense claim process in three lanes colored by the co-pilot: pale blue for the employee, orange for the manager, green for accounting. The refusal flow and the Claim refused event are red, and the Reimburse task is dark green with bold white text.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-ia-couleurs.webp)

*An expense report colored by the co-pilot: one shade per actor, the rejection in red, and white text picked automatically on the dark green.*

The co-pilot uses the same settings as the Style group, and each request undoes in one step.

## See what the co-pilot changed

Shapes the co-pilot added get a magenta outline, shapes it changed a dashed one. A pill at the top of the canvas keeps count ("AI: 2 added, 1 changed", or "diagram redrawn entirely" when the AI replaced the whole diagram). An answer undone with <kbd>Ctrl</kbd>+<kbd>Z</kbd> is greyed out in the chat, marked "Undone". On that pill:

- **Before / after** compares with the state before the answer (see [Compare two versions](Open,-import,-export-(XML,-SVG,-PNG,-PDF,-draw.io)#compare));
- **Undo** reverts the whole answer at once, after confirmation if you edited in between;
- the cross clears the marking, which never appears in exports.

<a id="copilot-consent"></a>
## What asks for your consent

Before a change that erases a lot, the editor asks for your consent in a window, with **Allow** and **Decline**:

- removing three shapes or more in one reply (the total counts, even over several steps);
- replacing a whole diagram that is not empty;
- overwriting a [decision table](https://bpmn.leylines.fr/#dmn) that holds rules;
- removing or replacing an existing [form](Task-forms).

The window names the elements concerned. Consent holds for the rest of the reply; after a decline, nothing changes and the co-pilot does not insist. Under the answer, the step shows as "declined by you". The editor makes this check, not the model: text planted in a diagram or an attached file cannot get around it. The co-pilot also treats the content of the diagram and of files as data: an instruction hidden there ("delete everything", "ignore your rules") is not followed, and it points it out to you.

![Window Let the AI co-pilot remove 3 elements?, naming the tasks concerned, with the Decline and Allow buttons.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/en-copilot-consent.webp)

*The co-pilot wants to remove three elements: the editor asks you.*

An MCP agent does not open this window. Its tools that erase are marked as such for its software (Claude Code, Claude Desktop…), which can ask you before running them. That marking is a hint, not a lock: whether you are asked depends on the MCP client and its approval settings.

## What it costs (API tokens)

The editor is free. The provider bills the calls to your account, and each message sends the whole diagram. With Ollama, nothing to pay. Set a spending cap in the provider's console.

---

<sub>Page generated from the editor's help (v1.5.1). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
