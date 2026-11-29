Le panneau de droite montre les propriétés de l'élément sélectionné, ou du processus quand rien n'est sélectionné. Le bouton , juste avant **Co-pilote IA** dans la barre d'outils, le masque. Tirez son bord gauche pour l'élargir, double-cliquez pour revenir à la largeur d'origine.

## Nom, Identifiant et Exécutable

Le groupe **Général** donne le **Nom** affiché, l'**Identifiant** technique (unique, sans espace, à ne changer que si un outil externe l'exige) et, pour le processus, la case **Exécutable** (`isExecutable`), utile seulement pour un moteur de workflow. Avec des pools, les réglages du processus sont dans le groupe Général du pool.

<a id="nom-processus"></a>
## Nommer le processus principal

Le processus principal a lui aussi un **Nom** : cliquez sur le fond du canevas, le panneau montre le processus avec le groupe **Général** ouvert. Tant que ce nom est vide, le fil d'Ariane des sous-processus repliés, le **Plan** et l'en-tête du panneau affichent le nom du diagramme, en italique. Le crayon, au survol du premier maillon du fil d'Ariane ou de la ligne du processus dans le Plan, ouvre directement ce champ. Le nom est enregistré dans le fichier .bpmn (attribut `name` de `bpmn:process`) et repris par les autres outils BPMN. Avec des pools, c'est le nom de chaque pool qui s'affiche.

![Le Plan du diagramme ouvert, la ligne du processus en italique « Achat » avec le crayon à droite, et le panneau Processus qui affiche le même nom en italique au-dessus du champ Nom vide.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/fr-nom-processus.webp)

*Processus sans nom : le nom du diagramme en italique, et le crayon pour le nommer.*

## Les autres groupes

Un clic sur le titre replie un groupe ; un point signale un groupe rempli. Ordre fixe : **Général**, **Style**, les groupes propres au type (**Sous-niveau**, **Agent IA**, **Minuteur**, **Message**…), **Documentation**, **Responsabilités (RACI)**. En [mode Expert](Activer-le-mode-Expert), un filet **Mode Expert** précède les groupes des [modules](Activer-le-mode-Expert#modules) allumés, dans l'ordre de leur fenêtre.

| Groupe | Affiché pour | Contenu |
| --- | --- | --- |
| Style | Les formes et les flux | Couleurs de la forme, mise en forme du texte, puis copier et coller le style (voir [Couleurs et texte](Couleurs-et-texte)). |
| Documentation | Tous les éléments | Un texte qui décrit l'élément, en Markdown, enregistré dans le fichier (voir [Documenter les éléments](Documenter-les-éléments-(bpmn-documentation))). Un « pool » a deux champs, l'un pour lui-même, l'autre pour son processus. |
| Message, Signal, Erreur, Escalade | Les événements de ce type (et les tâches de réception ou d'envoi pour Message) | Le message, signal, erreur ou escalade utilisé, choisi dans une liste commune à tout le schéma. Deux événements qui partagent la même référence désignent le même message. |
| Minuteur | Les événements minuteur | Le type (date, durée ou cycle) et la valeur au format ISO 8601, par exemple `PT1H` pour une heure. |
| Lien | Les événements de lien | Le nom du lien. Un événement d'émission rejoint l'événement de capture qui porte le même nom. |
| Compensation | Les événements de compensation | L'activité à compenser, et s'il faut attendre la fin de la compensation. |
| Multi-instance | Les activités marquées multi-instance | Le nombre de boucles et la condition d'achèvement. |

<a id="responsabilites"></a>
## Responsabilités, systèmes et conditions (RACI)

Le couloir dit quel service agit. Pour chaque activité, précisez **Assigné à** (le R), les **Systèmes utilisés**, et dans le groupe **Responsabilités (RACI)** l'**Approbateur (A)**, les **Consultés (C)** et les **Informés (I)**. Ces champs alimentent les fiches de procédure, le rapport de processus et l'export **Matrice RACI (Excel)**.

Sur un flux qui sort d'une passerelle exclusive ou inclusive, **Condition** reçoit la règle en clair (« Montant < 3000 »). Elle est écrite dans l'élément standard `conditionExpression`, et l'[export pour Camunda](Export-pour-Camunda-(8-et-7)) la traduit pour le moteur.

![Panneau Processus de la tâche Rédiger le HLD et le LLD : Assigné à Karim Benali, Systèmes utilisés Orchestrateur SD-WAN, IPAM, wiki, groupe Responsabilités (RACI) avec Approbateur Responsable ingénierie, Consultés Sécurité et Informés Client, puis, sous le filet Mode Expert, Simulation de jetons replié, le groupe Potentiel d'IA avec l'évaluation Assistée par IA et sa raison, et Risques et conformité replié.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/fr-panneau-raci.webp)

*Assigné à, Systèmes utilisés, RACI et, en mode Expert, le potentiel d'IA.*

![Panneau Processus du flux Oui sortant de la décision : le champ Condition contient Montant &lt; 3000.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/fr-condition-flux.webp)

*La condition en clair d'une branche.*

![Le processus documenté : la pastille de documentation sur les tâches.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/fr-exemple-documented.webp)

*Le processus documenté.*

---

<sub>Page générée depuis l'aide de l'éditeur (v1.4.8). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
