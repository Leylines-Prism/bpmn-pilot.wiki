Chaque élément a un champ **Documentation**, enregistré dans le fichier .bpmn. Le bouton **Ouvrir l'éditeur en grand** du champ, ou la pastille bleue de l'élément, ouvre la fenêtre de rédaction.

## La fenêtre de documentation

- **Écrire**, **Côte à côte** ou **Aperçu**, au choix. Le texte s'enregistre à mesure.
- La barre ajoute gras, italique, titre, listes et lien (<kbd>Ctrl</kbd>+<kbd>B</kbd>, <kbd>I</kbd>, <kbd>K</kbd>).
- **Modèle ▾** insère les titres adaptés au type : objectif, acteurs, entrées et sorties pour une activité, une ligne par branche pour une passerelle. Changer de modèle retire les titres restés vides et garde ce qui est écrit.
- **Dicter** transcrit votre voix sur votre appareil, sans rien envoyer. Pendant l'écoute, le bouton passe au rouge et un vu-mètre montre le niveau du micro et son nom : s'il reste plat, le son n'arrive pas. Si la voix est entendue sans qu'aucun texte ne revienne, un message le dit au bout de quelques secondes.
- **Rédiger avec le Co-pilote** propose une première version d'après le diagramme, en écrivant « à confirmer » là où il ne sait pas.

![Fenêtre de documentation de la tâche Valider en comité, en vue Côte à côte : le Markdown à gauche avec les titres Objectif, Acteurs, Entrées, Sorties, Règles, Références, l'aperçu mis en forme à droite. En haut, la barre de mise en forme, Modèle, le bouton micro et Rédiger avec le Co-pilote.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-documentation.webp)

*La fenêtre de documentation, en vue Côte à côte.*

![Barre de la fenêtre de documentation pendant une dictée : le bouton micro en rouge, puis le vu-mètre du micro et son nom.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-dictee.webp)

*Pendant la dictée : le bouton rouge et le niveau du micro.*

| Vous écrivez | Vous obtenez |
| --- | --- |
| `## Règles` | Un titre (de `#` à `######`) |
| `**48 h**`, `*urgent*` | Gras, italique |
| `- Assuré`, `1. Vérifier` | Liste à puces, liste numérotée (deux espaces devant pour une sous-liste) |
| `[Procédure](https://example.com)` | Un lien. Seules les adresses https, http et mailto sont gardées |
| `> Note`, ``code`` | Une citation, du code |

Les autres outils BPMN affichent ce Markdown tel quel, et il reste lisible.

## Repérer et retrouver la documentation

Une pastille bleue marque chaque élément documenté. Son survol donne un aperçu. En mode Expert, une pastille en pointillé marque les activités qui n'en ont pas. **Rechercher**, ou <kbd>Ctrl</kbd>+<kbd>F</kbd>, cherche aussi dans la documentation.

![Le processus d'achat avec une pastille bleue sur chaque élément documenté, et l'aperçu de la documentation de Valider en comité au survol de sa pastille.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-doc-pastilles.webp)

*Les pastilles, et l'aperçu au survol.*

## Utiliser la documentation

- En [Présentation](Présenter), un clic sur un élément affiche sa fiche.
- **Exporter**, puis **Fiches de procédure** en PDF, Markdown ou Word : une fiche par activité dans l'ordre du flux, avec la personne assignée, les systèmes, le RACI et la documentation. Une activité sans documentation est marquée « à compléter ».
- Le [rapport de processus](Rapport-de-processus), le co-pilote IA et les agents MCP s'en servent aussi.

![Le processus d'achat en mode Présentation, avec la fiche de la tâche Valider en comité ouverte à droite : objectif, acteurs, entrées, sorties, règles et références.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-doc-presentation.webp)

*La fiche d'une activité, en mode Présentation.*

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
