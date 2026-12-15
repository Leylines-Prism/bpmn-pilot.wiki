Une tâche de règle métier applique une décision : accorder un crédit, choisir un tarif. La norme DMN, de l'OMG comme BPMN, la décrit dans une table : des entrées, des sorties, une règle par ligne. L'éditeur relie chaque tâche à sa table, l'ouvre dans dmn-js et la range dans le fichier .bpmn.

![Une tâche de règle métier Classer le change avec sa pastille Table, et le groupe Table de décision (DMN) du panneau Processus : décision liée, résumé de la table, boutons Ouvrir la table et Délier.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-dmn-tache.webp)

*Une tâche liée à sa table : la pastille sur le canevas, le groupe Table de décision (DMN) dans le panneau.*

![L'intérieur du sous-processus Gérer le change : RFC créée, Classer le change (tâche de règle métier), passerelle Niveau ? vers Standard, Normal ou CAB, puis planification de la MW.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-exemple-change.webp)

*Le sous-processus Gérer le change, ouvert.*

![La table de décision Niveau d'approbation du change dans la fenêtre DMN : deux entrées, une sortie, cinq règles.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-exemple-decision.webp)

*La table du niveau d'approbation.*

<a id="dmn-lire"></a>
## Lire une table : Quand… Alors…

Chaque ligne est une règle. Les colonnes **Quand** (et **Et**) sont les entrées, ce que la décision examine. Les colonnes **Alors** sont les sorties, ce qu'elle décide. Une règle s'applique quand chaque entrée correspond à sa case. La colonne **Annotations** dit pourquoi, sans effet sur le calcul.

L'exemple **Plat du jour**, tiré des exemples officiels de dmn-js, choisit un plat d'après la saison et le nombre d'invités. Avec Hiver et 12 invités, seule la règle 2 s'applique (`"Hiver"`, `> 8`) : le plat est « Pâtes ».

![La table Choisir le plat de l'exemple Plat du jour : entrées Saison et Nombre d'invités, sortie Plat, six règles annotées. Le banc d'essai à droite, avec Hiver et 12, surligne la règle 2 et répond Plat = Pâtes.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-dmn-plat.webp)

*L'exemple Plat du jour au banc d'essai : Hiver et 12 invités donnent la règle 2.*

<a id="dmn-feel"></a>
## Écrire une règle (FEEL)

Le **+** sous la table ajoute une règle. Chaque case s'écrit en FEEL, le langage d'expression de DMN. Le type de la colonne (string, number, boolean, date…) se règle d'un double-clic sur son en-tête, avec son nom et ses valeurs prévues. La politique de résultat se choisit au-dessus de la table. Les cases que FEEL ne sait pas lire sont signalées dans le panneau, comme les autres constats.

| Case | Exemple | Correspond à |
| --- | --- | --- |
| Texte | `"Hiver"` | exactement Hiver. Les guillemets sont obligatoires : sans eux, Hiver serait le nom d'une variable. |
| Liste | `"Hiver","Printemps"` | l'une des valeurs |
| Nombre | `12` | exactement 12 |
| Comparaison | `<= 8`, `> 1000` | un nombre ou une date au-dessus ou au-dessous d'un seuil |
| Intervalle | `[10..30]`, `]1000..5000]` | entre deux bornes, comprises avec `[ ]`, exclues avec `] [` |
| Négation | `not("Hiver")` | tout sauf Hiver |
| Peu importe | `-` | toute valeur, case vide comprise |

Une sortie s'écrit de même : `"Pâtes"`, `10`, `true`.

<a id="dmn-politique"></a>
## Politique de résultat

Elle dit quoi faire quand plusieurs règles s'appliquent. Elle se choisit au-dessus de la table.

| Politique | Résultat |
| --- | --- |
| Unique | une seule règle au plus peut s'appliquer. Deux règles ensemble sont une erreur de la table. Par défaut. |
| Première | la première règle qui s'applique, de haut en bas. L'ordre des lignes compte. |
| Priorité | la règle dont la sortie vient en premier dans les valeurs prévues de la sortie. |
| Toutes | plusieurs règles peuvent s'appliquer si elles donnent la même sortie. |
| Collecte | la liste des sorties de toutes les règles qui s'appliquent, ou leur somme, minimum, maximum ou nombre. |
| Ordre des règles | la liste des sorties, dans l'ordre des lignes. |
| Ordre des sorties | la liste des sorties, dans l'ordre des valeurs prévues. |

<a id="dmn-vide"></a>
## Une table vide

Une table créée depuis une tâche n'a qu'une colonne **Entrée**, une colonne **Sortie** et aucune règle. Un encadré sous la table rappelle les étapes et propose **Remplir avec le Co-pilote**, **Ouvrir un exemple**, qui affiche Plat du jour sans toucher à votre diagramme (**Fermer l'exemple** ramène à votre table), et le lien vers cette aide. Il disparaît dès la première règle.

![Une table Classer le change vide, avec sous elle l'encadré Cette table n'a encore aucune règle : la lecture Quand… Alors…, quatre étapes, et les boutons Remplir avec le Co-pilote, Ouvrir un exemple et Aide sur les tables de décision.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-dmn-table-vide.webp)

*Une table sans règle et son encadré.*

<a id="dmn-lier"></a>
## Relier une tâche à sa table

Chaque tâche de règle métier porte une pastille : **Table** ouvre la table liée, **+ Table** en pointillé ouvre le groupe **Table de décision (DMN)**, une pastille rouge signale une décision disparue. Le groupe propose de créer une table, d'en lier ou d'en importer une, ou de la faire rédiger par le co-pilote. Une fois liée, il résume la table et ses constats.

<a id="dmn-fenetre"></a>
## La fenêtre de décision

La table s'ouvre en plein écran, éditable comme dans Camunda Modeler : règles, colonnes, types, valeurs prévues, politique de résultat. L'onglet **Exigences (DRD)** montre le diagramme des décisions. **Décisions du diagramme…**, dans le menu Expert, ouvre directement cet onglet avec toutes les décisions du fichier. Les cellules s'écrivent en FEEL : `"Pro"`, `< 1000`, `[1000..5000]`, `-` pour « toute valeur ».

**Retour au processus** ou <kbd>Échap</kbd> range les changements dans le diagramme, en une étape annulable.

![La fenêtre de décision en plein écran : onglets Table de décision et Exigences (DRD), table Évaluer le risque avec ses entrées Montant et Catégorie, sa sortie Risque et trois règles annotées.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-dmn-table.webp)

*La table de décision dans sa fenêtre, éditée avec dmn-js.*

<a id="dmn-tester"></a>
## Tester et comparer une table

**Tester** ouvre un banc d'essai : saisissez une valeur par entrée, **Évaluer** surligne les règles retenues et donne le résultat. **Un cas par règle** vérifie que chaque règle peut s'appliquer. Sur une table sans règle, il le dit au lieu d'un résultat vide.

![Le banc d'essai à droite de la table Évaluer le risque : Montant 500, Catégorie Particulier, et le résultat de Un cas par règle, trois cas conformes.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-dmn-banc.webp)

*Le banc d'essai : un cas par règle, tous conformes.*

**Comparer** liste ce qui a changé depuis l'ouverture, ou par rapport à un fichier .dmn, règle par règle.

![La comparaison à droite de la table : une règle modifiée, Risque passé de faible à moyen, surlignée en orange dans la table.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-dmn-comparer.webp)

*Une règle modifiée depuis l'ouverture de la fenêtre.*

<a id="dmn-controles"></a>
## Contrôles des tables

Sans IA, l'éditeur signale une table vide, un texte sans guillemets, une sortie hors de ses valeurs prévues, des règles qui se chevauchent avec la politique Unique, une valeur prévue jamais couverte, une tâche sans décision. Les constats paraissent dans le groupe, dans le rapport et dans `validate_diagram`.

<a id="dmn-fichiers"></a>
## Fichiers, Mes diagrammes et Camunda 8

Les décisions voyagent dans le .bpmn (`bpmnpilot:decisionModel`, `bpmnpilot:decisionRef`). Pour Camunda 8, la tâche liée reçoit aussi `zeebe:calledDecision`. **Fichier .dmn (décisions)…**, dans Ouvrir, importe un fichier DMN 1.1 à 1.3. **Décisions (fichier .dmn)**, dans Exporter, les enregistre à part. **Mes diagrammes** range les modèles de décision sous l'étiquette **DMN**.

<a id="dmn-tableur"></a>
## Passer par un tableur (Excel, CSV)

**Tableur** exporte la table en .xlsx ou en CSV, ou la remplace par un tableau importé, après confirmation. La décision garde son identifiant. Le plus simple pour écrire un tableau est de partir d'un export : la colonne A porte la politique de résultat, la ligne 1 nomme chaque colonne **Entrée**, **Sortie** ou **Annotation**, et chaque ligne suivante est une règle.

![Le menu Tableur ouvert au-dessus de la table Évaluer le risque : Exporter vers Excel (.xlsx), Exporter en CSV, Importer un tableau (.xlsx, .csv).](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-dmn-tableur.webp)

*Le menu Tableur de la fenêtre des décisions.*

<a id="dmn-copilote"></a>
## Avec le co-pilote IA

> [!NOTE]
> « Rédige la table de décision de la tâche Évaluer le risque : montant de la demande et catégorie de client en entrée, niveau de risque faible, moyen ou élevé en sortie, une règle par cas. »

Le co-pilote rédige la table et la lie à la tâche. Il peut aussi la tirer d'un barème ou d'une procédure joints.

**Remplir avec le Co-pilote**, dans l'en-tête de la fenêtre et dans l'encadré d'une table vide, lui confie la table affichée, à partir du nom de la décision, de la tâche qui l'appelle, de sa documentation et du processus. Il nomme entrées et sorties, donne leurs valeurs prévues, choisit la politique de résultat, écrit des règles annotées et les essaie une par une. Les règles existantes sont gardées, les cas manquants ajoutés. La fenêtre se ferme pendant qu'il travaille. Ses changements sont [marqués](Co-pilote-IA) et s'annulent avec <kbd>Ctrl</kbd>+<kbd>Z</kbd>. Sans modèle d'IA réglé, le bouton est grisé et un dit pourquoi.

Dans le groupe **Table de décision (DMN)**, **✦ Rédiger avec le Co-pilote** fait de même pour une tâche sans table, **✦ Remplir avec le Co-pilote** pour une table liée encore vide, et **✦ Expliquer et tester avec le Co-pilote** lui fait résumer et essayer une table remplie, sans la modifier. Un agent MCP reçoit la même demande avec le prompt `fill_decision_table`.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
