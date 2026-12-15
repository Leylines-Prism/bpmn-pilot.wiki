Installé, BPMN-Pilot s'ouvre dans sa propre fenêtre, depuis le menu Démarrer, le Dock ou l'écran d'accueil.

- **Chrome et Edge :** **Installer** dans la barre d'outils, quand votre navigateur le propose, ou l'icône dans la barre d'adresse.
- **Safari sur Mac :** **Fichier**, **Ajouter au Dock**.
- **iPhone et iPad :** **Partager**, **Sur l'écran d'accueil**.
- **Firefox** sur ordinateur n'installe pas les PWA.

![Bout droit de la barre d'outils : Aide, thème, langue, puis le bouton Installer, en dernier.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-installer.webp)

*Le bouton Installer, dans Chrome et Edge. Il disparaît une fois la PWA installée.*

*Version en ligne :*

<a id="hors-ligne"></a>
## Hors connexion (service worker)

Après une première visite, l'éditeur et l'aide s'ouvrent sans réseau. Le co-pilote, lui, en a besoin. Quand une version sort, un bandeau propose de **Recharger**, sans perdre le diagramme en cours.

![Bandeau sous la barre d'outils : une nouvelle version de BPMN-Pilot est disponible, avec un bouton Recharger et une croix.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-mise-a-jour.webp)

*Le bandeau d'une nouvelle version. La croix le ferme : la nouvelle version s'applique à la prochaine ouverture de l'éditeur.*

> [!NOTE]
> Sur iPhone et iPad, l'application installée a son propre stockage, séparé de Safari. Passez un diagramme de l'un à l'autre en fichier .bpmn.

*Version Docker :*

La version Docker s'installe sur localhost ou en HTTPS. Elle ne fonctionne pas hors connexion : le co-pilote, le serveur MCP et les diagrammes enregistrés passent par le serveur.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
