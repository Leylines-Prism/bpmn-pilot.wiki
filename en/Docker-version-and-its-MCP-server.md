*Online version:*

The editor also comes as a Docker version, on your machine or network. Drawing, the AI co-pilot and the tools given to an MCP agent are the same as here. It adds data sovereignty, and:

*Docker version:*

Compared with the online version, this version adds:

- API keys on the server, never in the browser;
- every provider, OpenAI included;
- saves and exports on the server, found again from any browser;
- a built-in MCP server, with no relay to install next to the agent: Claude Code, Claude Desktop or GitHub Copilot in VS Code draw in the open editor, style, tidy up, undo; the MCP state in the AI co-pilot panel gives the address and the settings to paste;
- the headless mode, where the agent works with no tab open.

The MCP server is meant for agents installed on a computer or a server of your network. Assistants used in a browser tab (claude.ai, ChatGPT, Le Chat…) cannot reach it: see the [FAQ](FAQ).

The MCP server also gives the agent modeling rules and ready-made prompts, in the agent's prompt menu or as commands (`/mcp__bpmn-pilot__review_diagram` in Claude Code): `model_process`, `model_collaboration`, `review_diagram`, `tidy_diagram`, `critique_description`, `review_against_request`, `add_agent_step`, `write_user_stories`, and for [Expert mode](Turn-on-Expert-mode) `propose_probabilities`, `rate_ai_potential`, `analyze_process`, `assess_compliance`, `model_from_event_log`, `fill_decision_table`. The [prompt examples](Prompt-examples) work too.

With Claude Code, the `bpmn-pilot-docker` plugin sets up the connection and adds a skill that chains these steps: review of the request, drawing, checks, comparison of the drawing with the request. The **Connect an agent** window gives the command, with the server address and the token.

<a id="without-browser"></a>
## Without an open browser (headless mode)

By default, the agent draws in an open editor tab. With `docker-compose.headless.yml` instead of `docker-compose.image.yml` (see the README), it needs no tab: the `renderer` service, a headless Chromium cut off from the internet and the API keys, opens the editor in an invisible tab, closed after 5 minutes without a call. The diagram is saved in **My diagrams**, under a name such as "Agent 2026-11-28 14h05", and the agent finds it again on the next call, even after that closing. With no tab open, documents follow the language of the diagram's labels.

If you open the editor meanwhile, a banner says so. **Open** loads the diagram in your tab, and the agent carries on there; without that click, it never touches your diagram. If your tab uses the co-pilot with an API key, the agent stays in the invisible tab: each AI has its own diagram. With the `returnFile` option, `export_diagram` returns the file to the agent.

![Banner at the top of the canvas: The agent is drawing “Agent 2026-11-29 10:10” without an open editor, with an Open button and a cross.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/en-bandeau-agent.webp)

*The banner that announces a diagram drawn without an open editor.*

## Your files in the Docker version

The server stores everything in `bpmn-data`, next to its compose file (or in `BPMN_DATA_DIR`):

- `diagrams`: one .bpmn per diagram of **My diagrams**. A .bpmn copied here appears in the list. Leave the hidden `.index.json` file in place.
- `exports`: exports to the server. Nothing is overwritten: a second `My process.pdf` becomes `My process (2).pdf`.

Installation is described in the [project README](https://github.com/Leylines-Prism/bpmn-pilot#readme).

---

<sub>Page generated from the editor's help (v1.4.8). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
