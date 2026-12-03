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

The MCP server also gives the agent modeling rules and ready-made prompts, in the agent's prompt menu or as commands (`/mcp__bpmn-pilot__review_diagram` in Claude Code): `model_process`, `model_collaboration`, `review_diagram`, `tidy_diagram`, `critique_description`, `review_against_request`, `add_agent_step`, `write_user_stories`, `apply_modeling_practices` (a longer guide, written from the ideas of the [Camunda Best Practices](https://docs.camunda.io/docs/components/best-practices/modeling/creating-readable-process-models/): beyond the happy path, common situations, engine ids, DMN hit policies), and for [Expert mode](Turn-on-Expert-mode) `propose_probabilities`, `rate_ai_potential`, `analyze_process`, `assess_compliance`, `model_from_event_log`, `fill_decision_table`. The [prompt examples](Prompt-examples) work too.

With Claude Code, the `bpmn-pilot-docker` plugin sets up the connection and adds a skill that chains these steps: review of the request, drawing, checks, comparison of the drawing with the request. The **Connect an agent** window gives the command, with the server address and the token.

<a id="without-browser"></a>
## Without an open browser (headless mode)

By default, the agent draws in an open editor tab. With `docker-compose.headless.yml` instead of `docker-compose.image.yml` (see the README), it needs no tab: the `renderer` service, a headless Chromium cut off from the internet and the API keys, opens the editor in an invisible tab, closed after 5 minutes without a call. The diagram is saved in **My diagrams**, under a name such as "Agent 2026-11-28 14h05", and the agent finds it again on the next call, even after that closing. With no tab open, documents follow the language of the diagram's labels.

If you open the editor meanwhile, a banner says so. **Open** loads the diagram in your tab, and the agent carries on there; without that click, it never touches your diagram. If your tab uses the co-pilot with an API key, the agent stays in the invisible tab: each AI has its own diagram. With the `returnFile` option, `export_diagram` returns the file to the agent.

![Banner at the top of the canvas: The agent is drawing “Agent 2026-11-29 10:10” without an open editor, with an Open button and a cross.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/en-bandeau-agent.webp)

*The banner that announces a diagram drawn without an open editor.*

## Your files in the Docker version

The server stores everything in `bpmn-data`, next to its compose file (or in `BPMN_DATA_DIR`):

- `diagrams`: one .bpmn per diagram of **My diagrams**. A .bpmn copied here appears in the list. Leave the hidden `.index.json` file in place.
- `exports`: exports to the server. Nothing is overwritten: a second `My process.pdf` becomes `My process (2).pdf`.

To back up this folder, encrypted, and restore it, see the [backup guide](https://github.com/Leylines-Prism/bpmn-pilot/blob/main/docs/backup.md).

<a id="docker-network"></a>
## Access from your other devices (network)

The Docker version has no user accounts. Only agent access (`/mcp`) asks for a token, `MCP_TOKEN`. The pages, the AI co-pilot (`/chat`) and saved diagrams (`/diagrams`) only check where the request comes from: that stops a foreign web page, not a program that writes its own headers. Anyone who reaches the server can therefore read, change or delete the saved diagrams, and use the server's API keys. If the server accepts keys typed in the browser (`BROWSER_KEYS=on`, off by default), it also calls the provider address given by the page: a public provider over HTTPS, or an address on your network declared in `RELAY_ENDPOINTS` (for Ollama). `RELAY_MODE=strict` limits these addresses to the ones declared. It applies to that relay only, not to the providers set in the compose file, which the administrator chooses, nor to the rest of the server's traffic: it is not a firewall.

The server also sets limits, adjustable in the compose file (`0` turns one off): 4 co-pilot conversations at a time (`CHAT_MAX_CONCURRENT`), 30 requests per minute and per address (`CHAT_RATE_LIMIT`), 500 diagrams (`DIAGRAMS_MAX_COUNT`), 1 GB for diagrams and their versions (`STORAGE_MAX_MB`) and 1 GB for exports (`EXPORTS_MAX_MB`). Past them, the request is refused with a message, and nothing is deleted to make room. These are caps checked by the application before each write, not strict disk quotas: two saves at the same moment can both pass. For a hard limit, give the data folder its own volume or a disk quota.

Anyone who reaches the server is treated as authorized: the network is the trust boundary, and there is no guest access. `MCP_TOKEN` protects `/mcp` only. Choose the network for the use:

- Personal use: the machine alone (`127.0.0.1`, the default).
- Small team: a private network, with access rules (ACL) that limit the server to authorized people and devices.
- Remote access: a VPN or an encrypted tunnel, also limited to authorized people and devices.

> [!NOTE]
> **Do not expose it on the internet**, neither through an open port nor through a proxy open to everyone.

Installation is described in the [project README](https://github.com/Leylines-Prism/bpmn-pilot#readme).

---

<sub>Page generated from the editor's help (v1.5.2). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
