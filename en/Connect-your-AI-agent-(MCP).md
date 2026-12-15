*Online version:*

Your own AI agent, installed on your computer (Claude Desktop, Claude Code, Cursor, GitHub Copilot in VS Code…), reads and draws in the diagram open in your tab, with the same tools and prompts as in the [Docker version](Docker-version-and-its-MCP-server). It goes through a local relay, `bpmn-pilot-mcp`, that it starts itself: the diagram goes from the agent to the tab through no other server, and the relay writes nothing to disk.

**Not to be confused with the [AI co-pilot](AI-co-pilot).** The co-pilot is built into the page and calls the provider with the API key entered in **Options**. The MCP agent is your own assistant, with its own subscription, model and context (mail, documents, memory): no API key is entered in the page.

1. Open the **AI co-pilot**, pick **MCP agent**, click the **MCP** state and pick your agent. Claude Desktop: **Download bpmn-pilot.mcpb**, then double-click the file, with no Node.js to install. Other agents: copy the line or block shown into their MCP settings (Node.js 20 or later).
2. Turn on **Local agent** (if not already picked, the co-pilot switches to [MCP agent](AI-co-pilot#active-ai)). Until then, the page opens no connection to your computer. Chrome and Edge ask once to allow access to the local network: accept.
3. Ask your agent: "Describe the diagram open in BPMN Pilot." The button then reads "MCP:" followed by the agent's name.

![Connect an agent window: agent choice (Claude Desktop, Claude Code, VS Code, Cursor), Download bpmn-pilot.mcpb button and Local agent switch, which connects your tab to your computer's relay.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/en-agent-local.webp)

*The Connect an agent window of the online version.*

The agent works in the tab used last: keep it open. An export (BPMN, PNG, SVG, PDF, Word, Excel, report…) comes back to the agent directly, or waits behind **Download**. Safari blocks the connection from an HTTPS page to your computer: use Chrome, Edge or Firefox. What goes where: [Privacy](Privacy). Assistants used in a browser tab (claude.ai, ChatGPT, Le Chat…) run on their vendor's servers and cannot reach your computer: use their desktop app, or an agent such as Claude Code.

With Claude Code, the BPMN Pilot plugin sets up the same connection and adds a modeling skill: it reviews the request, draws, checks and compares the drawing with the request. In a terminal: `claude plugin marketplace add Leylines-Prism/bpmn-pilot && claude plugin install bpmn-pilot@bpmn-pilot`. The **Connect an agent** window gives the command.

---

<sub>Page generated from the editor's help (v1.5.3). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
