Une version est un jalon nommé d'un diagramme de Mes diagrammes, comme « v1 validée métier ». Ouvrez **Versions…** dans le menu **Ouvrir**, ou **Versions** sur la ligne d'un diagramme de **Mes diagrammes**. Donnez un nom, une note si besoin, puis **Enregistrer une version**. Un diagramme qui n'est pas encore dans Mes diagrammes y est d'abord enregistré.

- **Comparer** ouvre la vue Avant/après entre la version et le diagramme ouvert. **Comparer avec** choisit une autre version à la place : la plus ancienne s'affiche à gauche.
- **Restaurer** remet le diagramme dans l'état de la version. Son état actuel est d'abord gardé dans une version « Avant restauration », et <kbd>Ctrl</kbd>+<kbd>Z</kbd> défait la restauration du diagramme ouvert.
- **Télécharger** donne le .bpmn de la version. **Renommer** et **Supprimer** ne touchent qu'à la version, jamais au diagramme. Supprimer un diagramme supprime ses versions.

Sur une [carte à plusieurs niveaux](Carte-à-plusieurs-niveaux-(activité-d'appel)), la case **Toute la carte** enregistre la même version sur chaque niveau en une fois. Restaurer cette version remet toute la carte dans son état de ce jour-là. Le [pack du projet](Ouvrir,-importer,-exporter-(XML,-SVG,-PNG,-PDF,-draw.io)#pack-du-projet) emporte les versions de chaque niveau et les rend quand on le rouvre.

![Fenêtre Versions du diagramme Achat interne : champs Nom de la version et Note, case Toute la carte, et deux versions, dont une enregistrée sur toute la carte.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-versions.webp)

*Deux jalons, dont un posé sur toute la carte.*

*Version en ligne :*

> [!NOTE]
> Les versions vivent dans votre navigateur, comme Mes diagrammes, 100 au plus par diagramme : voir [Où vit votre travail](Où-vit-votre-travail-(stockage-du-navigateur)). La fenêtre indique la place occupée.

*Version Docker :*

> [!NOTE]
> Les versions vivent avec leur diagramme : dans votre navigateur, ou sur le serveur pour un diagramme du serveur, dans le dossier caché `.versions`. 100 au plus par diagramme.

Un agent relié par MCP peut aussi poser un jalon avant une refonte (outil `save_version`) et lire la liste (`list_versions`). Il ne restaure jamais une version : cette décision vous revient.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
