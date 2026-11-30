*Online version:*

Your key goes through neither this site nor its host: it travels from your browser straight to the provider. The **Remember API keys on your device** box, in Options, decides where it is kept:

*Docker version:*

The safest is to set the keys on the server (see the [README](https://github.com/Leylines-Prism/bpmn-pilot#readme)): they never reach your browser. Entering keys in Options is off by default (`BROWSER_KEYS`). Once turned on, a key typed in Options goes through your server without being stored there. In your browser, the **Remember API keys on your device** box decides where it is kept:

| Box | Where the key is | Until when |
| --- | --- | --- |
| Unchecked (default) | The tab's session storage | Erased when you close the tab |
| Checked | The browser's local storage | Kept until you click **Clear API keys** |

The key is stored without encryption. The page runs no script from elsewhere. A malicious browser extension, or someone using your session, can still read a key kept in your browser.

Each key is tied to the address you entered it for. If the provider address changes afterwards, the editor asks for confirmation before sending the key there, on **Test** or **Save**, and the co-pilot refuses to send a message until it is given. In **Options**, the **Where requests go** box says where your messages, the diagram and attached files go: provider, address, transport (HTTPS or not), route and key status.

> [!WARNING]
> On a shared computer, leave the box unchecked and close the tab when you leave.

> [!NOTE]
> **Responsible use**
>
> Create a key for this editor only, short-lived and with a spending cap. If it leaks, it only works here and can be revoked without touching anything else.

---

<sub>Page generated from the editor's help (v1.5.1). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
