## La palette

En haut, les outils main , lasso , espace et connexion . Dessous, les formes : événements, tâches, passerelles, sous-processus, données, pools et couloirs. , en bas, ouvre la liste complète des éléments, avec une recherche.

<a id="profils-palette"></a>
## Choisir les éléments proposés (profils de palette)

**Palette**, tout en bas de la palette, choisit ce que proposent la palette, le menu contextuel et les listes **Ajouter un élément** et **Changer l'élément** :

- **Essentiel** : événement de début, tâche, passerelle exclusive, événement de fin. De quoi faire un premier diagramme sans le reste du vocabulaire BPMN. C'est le réglage de départ.
- **Complète** : tous les éléments BPMN.
- **Camunda 8** : masque ce que le moteur Camunda 8 n'exécute pas (passerelle complexe, transaction, événements d'annulation), d'après les règles de compatibilité de Camunda Modeler. Utile avant l'[export pour Camunda](Export-pour-Camunda-(8-et-7)).

Un point orange sur le bouton signale une palette réduite. Le profil ne change pas le diagramme : un élément déjà dessiné reste tel quel, et le co-pilote IA garde tous ses outils. Le choix est retenu dans ce navigateur.

![Le menu Éléments proposés ouvert depuis le bas de la palette, avec les profils Complète, Essentiel et Camunda 8, et à côté la palette réduite au profil Essentiel.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/fr-profils-palette.webp)

*Le choix du profil, et la palette Essentiel avec son point orange.*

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

![Menu contextuel d'une tâche sélectionnée : éléments à ajouter, connexion, changement de type, couleur, texte, copie du style et suppression.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/fr-menu-contextuel.webp)

*Le menu contextuel d'une tâche sélectionnée.*

## Changer l'élément

La clé à molette, ou la touche <kbd>R</kbd>, liste les types compatibles : une tâche devient tâche utilisateur, de service, activité d'appel, sous-processus. Tapez quelques lettres pour filtrer. Les icônes en haut à droite ajoutent ou retirent un marqueur : multi-instance parallèle , séquentielle , boucle .

## Annuler et rétablir

**Annuler** et **Rétablir**, en haut à gauche du canevas, reprennent un à un vos gestes et ceux du co-pilote. Après **Ranger** ou une mise en page du co-pilote, Annuler revient en une fois à l'état d'avant, et les gestes plus anciens ne s'annulent plus. Ouvrir un fichier repart d'un historique vide.

## Rechercher et zoomer

**Rechercher**, ou <kbd>Ctrl</kbd>+<kbd>F</kbd>, cherche dans les libellés, les identifiants et la documentation. <kbd>Entrée</kbd> sélectionne l'élément trouvé et centre la vue. À côté, **Dézoomer** et **Zoomer** changent le zoom d'un cran, le pourcentage entre les deux ouvre au clic une glissière pour régler le zoom de 20 % à 400 %, avec un bouton 100 %, et **Ajuster** montre tout le diagramme.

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

**Ouvrir la minicarte**, en haut à droite du canevas, montre le schéma entier. Faites glisser le cadre orange pour vous déplacer, ou cliquez à l'endroit voulu.

![Le processus en quatre couloirs, avec les passerelles Sites prêts ? et Post-checks OK ? et leurs boucles.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/fr-exemple-lanes.webp)

*Quatre couloirs, deux décisions, deux boucles.*

---

<sub>Page générée depuis l'aide de l'éditeur (v1.4.7). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
