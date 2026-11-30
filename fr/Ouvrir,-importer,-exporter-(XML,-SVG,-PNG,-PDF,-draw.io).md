## Ouvrir

**Ouvrir** lit un fichier .bpmn, .xml ou chiffré, un [pack du projet](Ouvrir,-importer,-exporter-(XML,-SVG,-PNG,-PDF,-draw.io)#pack-du-projet) (.zip), un tableau d'étapes, une grille d'atelier, un flowchart Mermaid, un fichier draw.io ou une [image PNG ou SVG exportée par BPMN Pilot](Ouvrir,-importer,-exporter-(XML,-SVG,-PNG,-PDF,-draw.io)#images-modifiables), choisi ou glissé sur la page. **Coller du XML…**, dans le même menu, reçoit le XML BPMN copié depuis un autre outil ou une réponse d'IA. Les fichiers de Camunda, Bizagi ou Signavio sont lus, et leur disposition est calculée s'il en manque une. Ce qui est propre à BPMN-Pilot (probabilités, sous-niveaux, étapes d'agent IA…) est ignoré sans erreur par les autres outils et conservé quand ils réenregistrent le fichier. Si le diagramme ouvert n'est pas vide, une confirmation précède son remplacement.

<a id="depuis-tableau"></a>
## Créer depuis un tableau (sans IA)

**Depuis un tableau…** transforme une liste d'étapes en diagramme. Collez les lignes copiées dans Excel, en-tête compris, ou choisissez un fichier .csv, .tsv ou .xlsx. Rien ne sort de la page. Les lignes s'affichent en grille, comme dans un tableur : lettres de colonnes, numéros de lignes, en-têtes sur la première ligne. Chaque cellule se modifie, et des lignes collées dans une cellule se répartissent à partir d'elle, en ajoutant les lignes qui manquent. Pour saisir plus de lignes, **Ajouter des lignes** en ajoute dix, et <kbd>Entrée</kbd> sur la dernière ligne en ajoute une. Un aperçu compte étapes, liens, décisions et couloirs, et signale les erreurs avant la création.

| Colonne | Contenu |
| --- | --- |
| ID | Identifiant de l'étape. Sans cette colonne, les lignes s'enchaînent dans l'ordre. |
| Description | Le libellé de l'étape, seule colonne obligatoire. Un libellé qui finit par « ? » devient une décision. |
| Étape suivante | Les ID des étapes suivantes, séparés par des virgules. Plusieurs ID après une décision donnent ses branches. |
| Libellé du lien | Les libellés des flux sortants, dans le même ordre (« Oui,Non »). |
| Type | Début, Fin, Décision, Parallèle, Utilisateur, Service, Manuelle, Envoi, Réception, Délai, Sous-processus… Vide : une tâche. |
| Fonction | Le rôle ou le service : un couloir par valeur. |
| Assigné à, Systèmes, Approbateur, Consultés, Informés, Commentaire | Facultatives : elles remplissent les [champs du même nom](Panneau-Processus#responsabilites) et la documentation de l'activité. |
| Risques, Contrôles, Exigences | Facultatives, pour le [mode Expert](Risques,-contrôles-et-exigences-(conformité)) : plusieurs valeurs dans une cellule, séparées par des points-virgules ou des retours à la ligne. |

Les en-têtes de Visio Data Visualizer et les colonnes Quoi / Qui / Comment sont reconnus. **Modèle (.xlsx)** donne un classeur à remplir. L'éditeur ajoute le début, la fin et les jonctions qui manquent.

![Fenêtre Créer un processus depuis un tableau : six lignes collées depuis Excel, affichées en grille avec les colonnes ID, Description, Étape suivante, Libellé du lien, Type et Fonction, et l'aperçu : 6 étapes, 6 liens, 1 décision, 4 couloirs.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-depuis-tableau.webp)

*Six lignes collées depuis Excel, et l'aperçu avant la création.*

<a id="grille-roles"></a>
## Grille rôles × tâches (atelier)

**Grille rôles × tâches…** : les rôles en colonnes, les tâches en lignes. Cliquez la case du rôle qui fait chaque tâche. Une tâche qui finit par « ? » devient une décision. **Continuer dans le tableau…** passe à la fenêtre précédente pour ajouter des branches ou des types.

![Fenêtre Grille rôles × tâches : trois rôles en colonnes (Salarié, Manager, Comptabilité) et quatre tâches, chacune cochée dans la colonne de son rôle, dont la décision Accord ?.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-grille-roles.webp)

*Quatre tâches réparties entre trois rôles, dont une décision.*

<a id="depuis-mermaid"></a>
## Créer depuis Mermaid (sans IA)

**Depuis Mermaid…** convertit un flowchart [Mermaid](https://mermaid.js.org/syntax/flowchart.html) (`flowchart` ou `graph`) en processus BPMN, rangé automatiquement. Collez le texte, ou choisissez un fichier .mmd, .mermaid ou .md (premier bloc ````mermaid`). Rien ne sort de la page. Un aperçu compte les éléments et liste ligne par ligne ce qui est ignoré. Un texte Mermaid collé dans **Coller du XML…**, ou un fichier .mmd glissé sur la page, ouvre la même fenêtre.

<table><thead><tr><th>Mermaid</th><th>BPMN</th></tr></thead><tbody><tr><td><code>A[texte]</code>, <code>A(texte)</code> et les formes sans équivalent</td><td>Tâche</td></tr><tr><td><code>A{texte}</code></td><td>Passerelle exclusive. Les libellés des liens qui en partent (<code>-->|oui|</code> ou <code>-- oui --></code>) deviennent les conditions des branches</td></tr><tr><td><code>A((texte))</code>, <code>A([texte])</code></td><td>Événement de début sans lien entrant, de fin sans lien sortant, intermédiaire sinon</td></tr><tr><td><code>A(((texte)))</code></td><td>Événement de fin</td></tr><tr><td><code>A[[texte]]</code></td><td>Activité d'appel, à lier ensuite à un <a href="Carte-à-plusieurs-niveaux-(activité-d'appel)">sous-niveau</a></td></tr><tr><td><code>A[(texte)]</code>, <code>A[/texte/]</code></td><td>Magasin de données, objet de données, reliés à la tâche par une association</td></tr><tr><td><code>@{ shape: fork }</code>, <code>@{ shape: delay }</code>, <code>@{ shape: comment }</code></td><td>Passerelle parallèle, événement de minuterie, annotation</td></tr><tr><td><code>subgraph Ventes … end</code></td><td>Un couloir par sous-graphe, ou un sous-processus déplié si vous cochez <strong>Les sous-graphes sont des étapes</strong></td></tr></tbody></table>

Une étape à plusieurs sorties reçoit une passerelle : exclusive si les liens portent un libellé, parallèle sinon. Les débuts, fins et convergences manquants sont ajoutés. Styles, clics et direction sont ignorés. Mermaid n'exprime ni piscines, ni messages, ni types de tâches : complétez-les à la main ou par le [Co-pilote IA](Co-pilote-IA). Les autres diagrammes Mermaid (séquence, états…) sont refusés.

Avec le profil [Logigramme](Dessiner#logigramme), chaque forme Mermaid devient la forme de logigramme qui lui correspond et reste une étape du flux : `([texte])` un début ou une fin, `{texte}` une décision, `[/texte/]` une entrée / sortie, `[(texte)]` une base de données, `[[texte]]` un sous-programme, `{{texte}}` une préparation, `@{ shape: doc }` un document, `@{ shape: sl-rect }` une saisie manuelle. Aucune passerelle n'est ajoutée.

![Fenêtre Créer un processus depuis Mermaid : un flowchart avec deux sous-graphes Ventes et Entrepôt, une décision En stock ? et un magasin de données, et l'aperçu : 3 tâches, 2 passerelles, 2 événements, 1 donnée, 2 couloirs.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-depuis-mermaid.webp)

*Le flowchart de l'exemple, et l'aperçu avant la création.*

![Le processus créé : deux couloirs Ventes et Entrepôt, l'événement Commande reçue, la passerelle En stock ? et ses branches oui et non, l'activité d'appel Commander au fournisseur, une convergence, les tâches Préparer la commande et Expédier, le magasin Stock et la fin Livrée.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-mermaid-resultat.webp)

*Le diagramme créé et rangé, prêt à compléter.*

<a id="depuis-drawio"></a>
## Ouvrir un fichier draw.io (diagrams.net)

**Depuis draw.io…** ouvre un fichier .drawio, ou un .xml enregistré par draw.io, compressé ou non. Le XML de draw.io collé dans **Coller du XML…** est lu aussi. Rien ne sort de la page. Tout garde sa position et son texte.

- **Dessiné avec la palette BPMN 2.0 de draw.io** : le fichier devient un vrai diagramme BPMN. Chaque forme prend son élément BPMN, dessiné avec les symboles de BPMN Pilot : événements et leur déclencheur (message, minuterie, erreur, signal…), événements attachés à une tâche, passerelles exclusive, parallèle, inclusive, complexe et basée sur les événements, tâches typées (utilisateur, service, manuelle…), sous-processus déployés avec leur contenu, activités d'appel, boucles et multi-instances, objets et stocks de données. Les pools et leurs couloirs deviennent des participants et des couloirs BPMN, les flèches entre deux pools des flux de message, les marques de flux par défaut et conditionnel sont gardées. Les autres formes de logigramme (document, base de données…) restent des formes de logigramme.
- **Logigramme** (sans forme BPMN) : les formes deviennent des formes de [logigramme](Dessiner#logigramme), les flèches des flux, avec leur libellé, et les couloirs (swimlanes) des couloirs BPMN. Une forme sans équivalent devient une étape. Le diagramme s'ouvre avec le profil Logigramme.

Seule la première page est lue. Une flèche qui ne relie pas deux formes est laissée de côté, et la barre d'état le signale.

![Un fichier draw.io ouvert dans BPMN Pilot : la pool Demande client et ses couloirs Commercial et Atelier, avec Début, Recevoir la demande, la décision Sur mesure ?, Devis, Fabriquer, Stock et Fin, aux positions du fichier d'origine.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-depuis-drawio.webp)

*Un logigramme draw.io avec deux couloirs, ouvert tel quel.*

![Un fichier dessiné avec la palette BPMN de draw.io, ouvert dans BPMN Pilot : le pool Boutique et ses couloirs Ventes et Entrepôt, un début de message, une tâche utilisateur avec une minuterie attachée, une passerelle exclusive avec son flux par défaut, une passerelle parallèle, un sous-processus déployé, une collection de données et un flux de message depuis le pool Client.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-drawio-bpmn.webp)

*Un processus dessiné avec la palette BPMN de draw.io : chaque forme devient l'élément BPMN correspondant.*

<a id="comparer"></a>
## Comparer deux versions (diff)

**Comparer avec un fichier…**, ou **Avant / après** sur la pilule du co-pilote, montre l'ancienne version à gauche et la version ouverte à droite. Vert pour l'ajouté, rouge pour le supprimé, orange pour le modifié, bleu (sur demande) pour ce qui a seulement bougé. Un clic dans la liste centre les deux vues sur l'élément.

![Fenêtre Avant / après : le diagramme d'avant le co-pilote à gauche, le diagramme actuel à droite, avec un élément ajouté en vert, un supprimé en rouge, un modifié en orange, et la liste des différences.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-avant-apres.webp)

*La fenêtre Avant / après, ouverte depuis la pilule du co-pilote.*

## Exporter

| Format | Pour quoi faire |
| --- | --- |
| Export fichier : .bpmn | Garder le diagramme, le rouvrir ici ou dans un autre outil BPMN |
| Export fichier : .xml | Le même contenu, pour les outils qui attendent l'extension .xml |
| Export fichier : .drawio | Continuer dans draw.io : les éléments BPMN prennent les formes de la palette BPMN 2.0 de draw.io, avec leurs marqueurs (type d'événement, de passerelle, de tâche, boucles). Formes de logigramme, pools, couloirs, textes, couleurs et tracés des flux sont gardés |
| Export fichier : Chiffré… | Envoyer un processus sensible : le fichier est chiffré par un mot de passe (voir ci-dessous) |
| BPMN pour Camunda : 8 ou 7 | En mode Expert : un fichier prêt pour le moteur, voir [Export pour Camunda](Export-pour-Camunda-(8-et-7)) |
| Export diagramme : SVG | Une image nette à toutes les tailles, pour le web ou un logiciel de dessin. Elle se rouvre pour être modifiée (voir [ci-dessous](Ouvrir,-importer,-exporter-(XML,-SVG,-PNG,-PDF,-draw.io)#images-modifiables)) |
| Export diagramme : PNG | Une image à coller dans un document, un e-mail ou une présentation. Elle se rouvre aussi |
| Export diagramme : PDF | Envoyer le schéma ou l'archiver |
| Fiches de procédure (PDF, Markdown ou Word) | Une fiche par activité, dans l'ordre du flux, avec sa documentation, la personne assignée, les systèmes et le RACI (voir [Documenter les éléments](Documenter-les-éléments)). Le document Word se modifie ensuite comme un autre. |
| Page de documentation (HTML) | Une page unique, à ouvrir dans tout navigateur : le diagramme, où un clic sur un élément ouvre sa fiche, puis toutes les fiches (voir [ci-dessous](Ouvrir,-importer,-exporter-(XML,-SVG,-PNG,-PDF,-draw.io)#page-documentation)) |
| Matrice RACI (Excel) | Un classeur : une ligne par activité, une colonne par rôle, et les lettres R, A, C, I (voir [Responsabilités](Panneau-Processus#responsabilites)) |
| Récits utilisateur (Markdown) | En mode Expert : les récits et critères d'acceptation de chaque activité, voir [Récits utilisateur](Récits-utilisateur-et-critères-d'acceptation-(user-stories)) |
| Code à copier : XML… | Copier le code pour le coller ailleurs, ou le télécharger |
| Code à copier : Mermaid… | Le diagramme en flowchart Mermaid, à coller dans un README ou un wiki qui affiche Mermaid (GitHub, GitLab…). **Copier pour un README** l'entoure d'un bloc ````mermaid`. Les positions, les couleurs et le détail des types n'ont pas d'équivalent |
| Imprimer… | Imprimer le schéma seul, sans l'éditeur autour : il tient sur une page, l'orientation suit sa forme |

![Menu Exporter ouvert en mode Expert : Destination, Export fichier en .bpmn, chiffré, .xml, .drawio ou lien, BPMN pour Camunda 8 et 7, Export diagramme en SVG, PNG ou PDF, Fiches de procédure en PDF, Markdown et Word, Pack du projet, Page de documentation (HTML), Matrice RACI (Excel), Récits utilisateur (Markdown), Code à copier en XML ou Mermaid, Imprimer.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-menu-exporter.webp)

*Le menu Exporter, en mode Expert.*

*Version en ligne :*

Dans la version Docker, le menu commence par une **Destination** : téléchargement, serveur ou les deux.

*Version Docker :*

Le menu commence par une **Destination** : **Téléchargement**, **Serveur** (voir [Vos fichiers dans la version Docker](Version-Docker-et-son-serveur-MCP)) ou **Les deux**. Votre navigateur retient ce choix.

Le [rapport de processus](Rapport-de-processus) et les fichiers .dmn sont dans la partie [Mode Expert](Activer-le-mode-Expert).

<a id="images-modifiables"></a>
## Images qui se rouvrent (PNG et SVG modifiables)

Comme celles de draw.io, les images SVG et PNG exportées portent le fichier .bpmn complet : **Ouvrir** les rouvre comme un diagramme, prêt à modifier. Partout ailleurs, l'image s'affiche normalement. Le diagramme est rangé dans un bloc de texte du PNG et dans les métadonnées du SVG : une image retouchée ou recompressée par un autre logiciel peut le perdre. Une image qui ne le contient pas est refusée avec un message.

<a id="page-documentation"></a>
## Page de documentation (HTML)

**Page de documentation (HTML)** produit un seul fichier .html, lisible sans BPMN-Pilot et hors ligne : à joindre à un e-mail ou à déposer sur un intranet. Un clic sur un élément du diagramme ouvre sa fiche. Toutes les fiches suivent, dans l'ordre du flux. La page ne charge rien d'extérieur et s'imprime avec ses fiches.

![Page de documentation ouverte dans un navigateur : le titre Achat interne, le diagramme, la tâche Vérifier le budget en surbrillance et sa fiche à droite avec son couloir, ce qui la précède et la suit, sa documentation et ses récits utilisateur.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-page-documentation.webp)

*La page de documentation, fiche de Vérifier le budget ouverte.*

## Exports demandés à l'IA

« Exporte le diagramme en PDF » : le co-pilote ou un agent MCP produit le même fichier que le menu, y compris rapport de processus, fiches de procédure, page de documentation, matrice RACI, récits utilisateur, décisions (.dmn) et BPMN pour Camunda 8 ou 7, même module éteint. Un agent peut demander le document en français ou en anglais. Seul le fichier chiffré reste manuel : le mot de passe ne passe jamais par l'IA. Le téléchargement n'a lieu qu'après un clic sur **Télécharger**, dans la bannière en bas du canevas.

![Bannière en bas du canevas : L'IA a exporté Demande de congé.pdf, avec un bouton Télécharger et une croix pour fermer.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-export-ia.webp)

*La bannière qui suit un export demandé à l'IA.*

*Version Docker :*

Le fichier est aussi déposé dans le dossier exports du serveur, sans écraser un fichier existant.

<a id="fichier-chiffre"></a>
## Fichier chiffré (AES-256)

**Chiffré…**, dans **Export fichier**, demande un mot de passe de 8 caractères au moins et télécharge un .bpmn.enc chiffré dans votre navigateur (AES-256-GCM, clé PBKDF2-SHA-256, 600 000 tours). Le mot de passe n'est gardé nulle part : perdu, le fichier est perdu. Transmettez-le par un autre canal. Seul BPMN-Pilot rouvre ce fichier, sans le garder dans la sauvegarde automatique.

![Fenêtre Fichier .bpmn chiffré : explication du chiffrement, champs Mot de passe et Confirmer le mot de passe, boutons Annuler et Chiffrer et enregistrer.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-mot-de-passe.webp)

*La fenêtre du mot de passe, avant l'enregistrement.*

<a id="lien-de-partage"></a>
## Lien de partage

**Lien…**, dans **Export fichier**, fabrique une adresse qui ouvre le diagramme dans BPMN-Pilot, avec tout ce que porte le .bpmn : propriétés, documentation, décisions, formulaires, objectifs, couleurs. Le diagramme est compressé dans la partie de l'adresse qui suit le `#`, que votre navigateur n'envoie jamais au serveur, ni à la mesure d'audience. Rien n'est stocké en ligne : le lien *est* le diagramme.

- **Lecture seule** ouvre le diagramme en mode Présentation : rien ne se modifie par mégarde. Échap ou la croix passe à l'édition. Ce choix voyage dans le lien, chiffré avec lui s'il a un mot de passe.
- **Protéger par un mot de passe** chiffre le lien comme un [fichier chiffré](Ouvrir,-importer,-exporter-(XML,-SVG,-PNG,-PDF,-draw.io)#fichier-chiffre) (AES-256-GCM). Envoyez le mot de passe par un autre canal. Un diagramme ouvert par un lien protégé n'entre pas dans la sauvegarde automatique.
- Un exemple de 30 éléments donne un lien d'environ 2 000 caractères. Au-delà de 8 000, certaines messageries coupent les liens ; au-delà de 32 000, la fenêtre propose le fichier .bpmn.
- À l'ouverture du lien, une confirmation précède le remplacement d'un diagramme déjà ouvert, puis l'adresse est nettoyée. Les sous-niveaux liés ne suivent pas : pour une carte entière, envoyez le [pack du projet](Ouvrir,-importer,-exporter-(XML,-SVG,-PNG,-PDF,-draw.io)#pack-du-projet).
- Un agent connecté par MCP fabrique le même lien avec l'outil `get_share_link`, en lecture seule ou avec un mot de passe si vous le lui demandez.

![Fenêtre Lien de partage : explication, cases Lecture seule et Protéger par un mot de passe cochées, champs du mot de passe, bouton Chiffrer le lien, le lien chiffré et sa longueur, boutons Partager et Copier le lien.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-lien-de-partage.webp)

*Un lien en lecture seule, protégé par un mot de passe.*

<a id="pack-du-projet"></a>
## Pack du projet (.zip)

**Pack du projet (.zip)…** réunit dans une seule archive le diagramme ouvert et tous les niveaux de sa [carte](Carte-à-plusieurs-niveaux-(activité-d'appel)), depuis le plus haut, en suivant les activités appelantes liées. Le reste de Mes diagrammes n'y entre pas. Chaque niveau a son dossier (`01 Vente`, `02 Livraison`…) avec son .bpmn et, au choix : ses [versions nommées](Versions-nommées) (dans `versions/`), décisions (.dmn) et formulaires (.form), image SVG, PDF du diagramme, page de documentation HTML, fiches de procédure (PDF, Word, Markdown) et, en mode Expert, rapport de processus. Un `README.md` donne l'arborescence et la liste des fichiers.

Pour faire les documents, chaque niveau passe à tour de rôle dans le canevas, puis le diagramme ouvert revient : **Annuler** repart de là. **Ouvrir** rouvre le pack : ses diagrammes rejoignent Mes diagrammes avec leurs versions, les liens entre niveaux sont refaits et le niveau le plus haut s'ouvre.

![Fenêtre Pack du projet : trois niveaux en arborescence, Vente, Livraison et Commandes, puis les documents à joindre pour chaque niveau, et le bouton Créer le pack.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-pack-du-projet.webp)

*Trois niveaux et les documents à joindre.*

## Imprimer

**Imprimer…** imprime le schéma seul sur une page, en paysage ou en portrait selon sa forme. Pour un très long processus, préférez le PDF ou le SVG.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.1). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
