Once installed, BPMN-Pilot opens in its own window, from the Start menu, the Dock or the home screen.

- **Chrome and Edge:** **Install** in the toolbar, when your browser offers it, or the icon in the address bar.
- **Safari on Mac:** **File**, **Add to Dock**.
- **iPhone and iPad:** **Share**, **Add to Home Screen**.
- **Firefox** on desktop does not install PWAs.

![Right end of the toolbar: Help, theme, language, then the Install button, last.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/en-installer.webp)

*The Install button, in Chrome and Edge. It disappears once the PWA is installed.*

*Online version:*

<a id="offline"></a>
## Offline (service worker)

After a first visit, the editor and the help open without a network. The co-pilot needs one. When a new version comes out, a banner offers to **Reload**, keeping the current diagram.

![Banner under the toolbar: a new version of BPMN-Pilot is available, with a Reload button and a cross.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/en-mise-a-jour.webp)

*The banner of a new version. The cross closes it: the new version applies the next time you open the editor.*

> [!NOTE]
> On iPhone and iPad, the installed app has its own storage, separate from Safari. Move a diagram from one to the other as a .bpmn file.

*Docker version:*

The Docker version installs on localhost or over HTTPS. It does not work offline: the co-pilot, the MCP server and saved diagrams go through the server.

---

<sub>Page generated from the editor's help (v1.5.0). Changes made here are replaced at the next release: edit `help.html` in the repository.</sub>
