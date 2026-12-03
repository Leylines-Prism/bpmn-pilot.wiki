## La palette

En haut, les outils main , lasso , espace et connexion . Dessous, les formes : événements, tâches, passerelles, sous-processus, données, pools et couloirs. , en bas, ouvre la liste complète des éléments, avec une recherche.

<a id="profils-palette"></a>
## Choisir les éléments proposés (profils de palette)

**Palette**, tout en bas de la palette, choisit ce que proposent la palette, le menu contextuel et les listes **Ajouter un élément** et **Changer l'élément** :

- **Essentiel** : événement de début, tâche, passerelle exclusive, événement de fin. De quoi faire un premier diagramme sans le reste du vocabulaire BPMN. C'est le réglage de départ.
- **Logigramme** : les formes d'un logigramme classique, posées sur des éléments BPMN. Voir [Dessiner un logigramme](Dessiner#logigramme).
- **Complète** : tous les éléments BPMN.
- **Camunda 8** : masque ce que le moteur Camunda 8 n'exécute pas (passerelle complexe, transaction, événements d'annulation), d'après les règles de compatibilité de Camunda Modeler. Utile avant l'[export pour Camunda](Export-pour-Camunda-(8-et-7)).

Un point orange sur le bouton signale une palette réduite. Le profil ne change pas le diagramme : un élément déjà dessiné reste tel quel, et le co-pilote IA garde tous ses outils. Le choix est retenu dans votre navigateur.

![Le menu Éléments proposés ouvert depuis le bas de la palette, avec les profils Essentiel, Logigramme (coché), Complète et Camunda 8, au-dessus de la palette du profil Logigramme.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-profils-palette.webp)

*Le choix du profil, et la palette Logigramme avec son point orange.*

<a id="logigramme"></a>
## Dessiner un logigramme (flowchart)

Le profil **Logigramme** propose les symboles d'un organigramme de programme, d'après la norme ISO 5807, redessinés pour BPMN Pilot. Chaque forme reste un élément BPMN marqué de sa forme : le fichier reste du BPMN valide, et un autre outil BPMN affiche l'élément d'origine. Flux, rangement, contrôle, co-pilote IA et exports fonctionnent comme pour un processus.

| Forme | Usage | Élément BPMN |
| --- | --- | --- |
| Début, Fin (terminateur) | Entrée et sortie du logigramme | Événement de début ou de fin |
| Étape | Une action | Tâche |
| Décision | Une question, le texte dans le losange ; les flèches qui en partent portent les réponses | Passerelle exclusive |
| Entrée / sortie | Une donnée reçue ou produite | Tâche |
| Document | Un document produit ou lu | Tâche |
| Base de données | Une lecture ou une écriture en base | Tâche |
| Saisie manuelle | Une saisie au clavier | Tâche |
| Préparation | Un réglage ou une initialisation | Tâche |
| Sous-programme | Une procédure détaillée ailleurs, à lier à un [sous-niveau](Carte-à-plusieurs-niveaux-(activité-d'appel)) | Activité d'appel |
| Texte libre | Un commentaire sans cadre (pointillé à l'écran tant qu'il est vide, jamais exporté) | Annotation |

Le menu contextuel d'une forme ajoute à la suite une étape, une décision ou une fin, déjà reliées. **… Ajouter une autre forme** ouvre la liste des autres formes. **Changer l'élément** passe d'une forme à l'autre au même endroit, ou rend l'aspect BPMN. Le texte d'un début, d'une fin ou d'une décision se tape dans la forme. Toutes les formes se redimensionnent par les poignées de leur sélection, le texte suivant la nouvelle taille ; les éléments BPMN gardent leur taille d'origine. Plusieurs flèches peuvent arriver sur une même étape : le contrôle ne le signale pas dans ce profil. Un fichier qui contient des formes de logigramme s'ouvre dans ce profil.

Au [Co-pilote IA](Co-pilote-IA) ou à un agent MCP, demandez « un logigramme » : il donne leur forme aux éléments qu'il pose.

![Un logigramme de traitement de commande : Début, Commande reçue (entrée / sortie), Saisir la commande (saisie manuelle), la décision En stock ? avec ses branches Oui et Non, Bon de livraison (document), Expédier le colis, Base des stocks, Fin, et sur la branche Non le sous-programme Commander au fournisseur et la préparation Réserver un quai, qui reboucle sur la décision. À gauche, la palette du profil Logigramme ; à droite de la forme sélectionnée, son menu contextuel.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-logigramme.webp)

*Un logigramme, la palette du profil et le menu contextuel d'une forme.*

## Le menu contextuel

Il apparaît à côté de l'élément sélectionné. Pour une tâche :

- ajoutent à droite une fin, une passerelle, une tâche ou un événement intermédiaire, déjà reliés.
- **Ajouter une annotation** pose un commentaire relié.
- **Ajouter un élément** ouvre la liste de tout ce qui peut suivre.
- **Relier à un autre élément**, puis un clic sur la cible, trace un flux.
- **Changer l'élément** change le type sans redessiner.
- **Supprimer** retire l'élément et ses flux.
- **Choisir la couleur** et **Mise en forme du texte** : voir [Couleurs et texte](Couleurs-et-texte).
- **Copier le style** retient fond, contour, police et couleur du texte. **Coller le style** les applique à la sélection.

![Menu contextuel d'une tâche sélectionnée : éléments à ajouter, connexion, changement de type, couleur, texte, copie du style et suppression.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-menu-contextuel.webp)

*Le menu contextuel d'une tâche sélectionnée.*

<a id="selection-multiple"></a>
## Plusieurs éléments à la fois (sélection multiple)

L'outil lasso, ou la touche <kbd>L</kbd>, trace un cadre : tout ce qui y tient entièrement est sélectionné, flux compris. Sans outil, un glisser sur le fond avec <kbd>Maj</kbd> enfoncée fait de même. <kbd>Maj</kbd>+clic ajoute ou retire un élément, <kbd>Ctrl</kbd>+<kbd>A</kbd> prend tout. La sélection se déplace d'un bloc, à la souris ou aux flèches. Le menu contextuel propose alors la suppression, la couleur, la mise en forme du texte, le collage d'un style copié et l'alignement.

**Aligner les éléments** aligne les bords gauches, les centres ou les bords droits, puis les hauts, les milieux ou les bas. Il répartit aussi les éléments à intervalles égaux, à partir de trois. Pour remettre droite une rangée, prenez **Centrer verticalement** ; pour une colonne, **Centrer horizontalement**. Une option grisée empilerait des éléments les uns sur les autres, ou ferait sortir un élément de son participant ou de son sous-processus : son infobulle dit pourquoi. Les couloirs ne s'alignent pas : ils suivent leur participant. **Annuler** revient en une fois à l'état d'avant.

![Quatre éléments en rangée sélectionnés au lasso, et le menu Aligner les éléments : Aligner à gauche, Centrer horizontalement et Aligner à droite sont grisés, les autres options restent disponibles.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-aligner.webp)

*Une rangée sélectionnée au lasso : les options qui l'empileraient sont grisées.*

## Changer l'élément

La clé à molette, ou la touche <kbd>R</kbd>, liste les types compatibles : une tâche devient tâche utilisateur, de service, activité d'appel, sous-processus. Tapez quelques lettres pour filtrer. Les icônes en haut à droite ajoutent ou retirent un marqueur : multi-instance parallèle , séquentielle , boucle .

## Annuler et rétablir

**Annuler** et **Rétablir**, en haut à gauche du canevas, au-dessus de la palette, reprennent un à un vos gestes et ceux du co-pilote. Après **Ranger** ou une mise en page du co-pilote, Annuler revient en une fois à l'état d'avant, et les gestes plus anciens ne s'annulent plus. Ouvrir un fichier repart d'un historique vide.

## Rechercher et zoomer

**Rechercher**, ou <kbd>Ctrl</kbd>+<kbd>F</kbd>, cherche dans les libellés, les identifiants et la documentation. <kbd>Entrée</kbd> sélectionne l'élément trouvé et centre la vue. Rechercher et Plan sont à droite de la palette, sous le zoom. Le zoom suit Annuler et Rétablir : **Dézoomer** et **Zoomer** changent le zoom d'un cran, le pourcentage entre les deux ouvre au clic une glissière pour régler le zoom de 20 % à 400 %, avec un bouton 100 %, et **Ajuster** montre tout le diagramme.

**Plan**, à côté de Rechercher, déroule l'arborescence du diagramme, tous niveaux : processus et participants, sous-processus, activités liées à un sous-niveau, tâches liées à une table de décision. Un clic ouvre l'élément ; le niveau affiché est marqué. Aussi dans la barre du mode Présentation.

L'arbre n'a pas de noms à lui : chaque ligne reprend le nom saisi sur le bloc, par double-clic ou dans le panneau de propriétés. Pour renommer une ligne, renommez le bloc.

- Processus ou participant : le champ **Nom** du participant, sinon **Nom du processus** (panneau du processus quand rien n'est sélectionné). Sans nom : « Processus principal ».
- Sous-processus : son champ **Nom**. Sans nom : « Sous-processus ».
- Activité liée à un sous-niveau : son champ **Nom**, puis, après une flèche, le **Diagramme lié** du groupe **Sous-niveau**, c'est-à-dire le nom du fichier dans **Mes diagrammes**, quand les deux diffèrent.
- Tâche liée à une table de décision : son champ **Nom**, sinon l'identifiant de la **Décision liée** (groupe **Table de décision (DMN)**).

## Raccourcis clavier

Sur Mac, <kbd>Cmd</kbd> remplace <kbd>Ctrl</kbd>.

| Touche | Effet |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd>, <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Annuler, rétablir |
| <kbd>Ctrl</kbd>+<kbd>C</kbd>, <kbd>Ctrl</kbd>+<kbd>V</kbd> | Copier, coller, y compris d'un onglet à l'autre |
| <kbd>Ctrl</kbd>+<kbd>Maj</kbd>+<kbd>C</kbd> | Copier la sélection en image, à coller dans un document ou une présentation |
| <kbd>Suppr</kbd> | Supprimer la sélection |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | Tout sélectionner |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Chercher un élément par son nom |
| <kbd>E</kbd> | Modifier le libellé de l'élément sélectionné |
| <kbd>A</kbd>, <kbd>N</kbd> | Ajouter un élément après la sélection, créer un élément |
| <kbd>R</kbd> | Changer le type de l'élément |
| <kbd>H</kbd>, <kbd>L</kbd>, <kbd>S</kbd>, <kbd>C</kbd> | Outils main, lasso, espace et connexion |
| <kbd>Ctrl</kbd>+molette, <kbd>Ctrl</kbd>+<kbd>+</kbd>, <kbd>Ctrl</kbd>+<kbd>−</kbd> | Zoomer, dézoomer |
| <kbd>Ctrl</kbd>+<kbd>0</kbd> | Revenir au zoom 100 % |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Mettre à jour l'enregistrement dans **Mes diagrammes** |

## La minicarte

**Ouvrir la minicarte**, en haut à droite du canevas, montre le schéma entier, centrée sur la vue en cours et à son zoom. Faites glisser le cadre orange pour vous déplacer, ou cliquez à l'endroit voulu. Sur un canevas étroit, ce bouton et **Présentation** n'affichent que leur pictogramme ; leur nom reste dans l'infobulle.

![Le processus en quatre couloirs, avec les passerelles Sites prêts ? et Post-checks OK ? et leurs boucles.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-exemple-lanes.webp)

*Quatre couloirs, deux décisions, deux boucles.*

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.2). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
