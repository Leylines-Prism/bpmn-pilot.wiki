<details>
<summary>Can I connect claude.ai, ChatGPT or Le Chat in the browser?</summary>

No. These assistants run on their vendor's servers, which can reach neither your computer nor a private server. The local relay only listens on your computer. They cannot send the `MCP_TOKEN` token either, and this version is not made to be published on the internet. Use your assistant's desktop app (Claude Desktop…) or an agent installed on your computer (Claude Code, Cursor, GitHub Copilot in VS Code). The [AI co-pilot](AI-co-pilot) stays available in the page.

</details>

<details>
<summary>Do I need an account?</summary>

*Online version:*

No. Only the AI co-pilot needs an API key from a provider. An MCP agent keeps its own subscription, with no key in the page.

*Docker version:*

No. Only the AI co-pilot needs an API key, on the server or in Options (only if the server provides none). An MCP agent keeps its own subscription.

</details>

<details>
<summary>Can I use the editor without AI?</summary>

Yes: drawing, checks, simulation, saving and exports work without a key.

</details>

<details>
<summary>My diagrams are gone. What happened?</summary>

*Online version:*

They live only in your browser, on your device: absent elsewhere, in private browsing or after clearing the site data. Export to .bpmn what you want to keep.

*Docker version:*

Those in **This browser** only show in your browser, and not in private browsing or after clearing the site data. Those on the Server open everywhere.

</details>

*Online version:*

<details>
<summary>"Test" fails with OpenAI.</summary>

OpenAI sometimes refuses calls made from a web page. Pick another provider, or the Docker version, which goes through its server.

</details>

*Online version:*

<details>
<summary>My MCP agent does not draw.</summary>

Check that the AI co-pilot works with the [MCP agent](AI-co-pilot#active-ai), that **Local agent** is on in the connection window, and that the agent is running: it starts the relay. If the window keeps saying "Waiting for the relay", restart the agent. If it reports that port 3333 is already in use, another agent already runs the relay: close it. In Chrome or Edge, a refused local network access is restored from the padlock in the address bar.

</details>

*Docker version:*

<details>
<summary>My MCP agent does not draw.</summary>

Check that the AI co-pilot works with the [MCP agent](AI-co-pilot#active-ai). The agent draws in the last editor tab used: keep it open, or switch to the [headless mode](Docker-version-and-its-MCP-server#without-browser). In the co-pilot panel, the state should read "MCP: ready", then the agent's name once it connects ("MCP: Claude Code"). A click gives the address and settings again.

A 401 "MCP is closed" error means the editor is served under a name other than localhost, without a token. Generate a token in **Connect an agent**, put it in `MCP_TOKEN`, restart, and paste the setting into the agent again.

</details>

<details>
<summary>An export to the server, or a save to My diagrams, fails.</summary>

The server cannot write to its data folder, which the message names. The `data-init` service prepares it at each start. If the error persists, the folder belongs to another user than the server's (1000, or `PUID` and `PGID`): see `docker compose logs mcp`.

</details>

<details>
<summary>How do I check what my model can do?</summary>

`docker compose exec mcp node mcp/check-providers.js` tries each model set on the server: answer, tool call, image, PDF. It tells a setup error from a model limit, for a few hundred tokens per model.

</details>

<details>
<summary>The co-pilot drew something unexpected.</summary>

**Undo**, on the pill, reverts the whole answer. Or ask for the fix in a few words. A precise description (actors, decisions, error cases) and a stronger model give better results.

</details>

<details>
<summary>Can I open my files in another BPMN tool?</summary>

Yes: Camunda Modeler, Bizagi, Signavio and any BPMN 2.0 compliant tool.

</details>

---

<sub>Page generated from the editor's help (v1.5.2). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
