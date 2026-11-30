Une tâche utilisateur demande quelque chose à une personne : un montant, une catégorie, un accord. Le module **Formulaires des tâches** décrit ce qu'elle saisit, avec form-js, l'éditeur de formulaires de bpmn.io que Camunda utilise aussi. Le formulaire est rangé dans le fichier .bpmn, sur la tâche. Allumez le module dans [Choisir les modules](Activer-le-mode-Expert#modules) : il est éteint par défaut.

![La tâche utilisateur Saisir la note de frais avec sa pastille Formulaire, et le groupe Formulaire du panneau Processus : deux champs, Montant et Catégorie, les variables remplies, et les boutons Modifier le formulaire, Exporter .form et Retirer.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/fr-formulaire-tache.webp)

*Une tâche et son formulaire : la pastille sur le canevas, le groupe Formulaire dans le panneau.*

<a id="formulaire-creer"></a>
## Créer un formulaire

Chaque tâche utilisateur porte une pastille : **Formulaire** ouvre son formulaire, **+ Formulaire** en pointillé ouvre le groupe **Formulaire** du panneau. Le groupe propose **+ Créer un formulaire**, **Importer un fichier .form…** ou **✦ Rédiger avec le Co-pilote**. Une tâche simple devient tâche utilisateur. Un événement de début peut aussi porter le formulaire qui lance le processus.

<a id="formulaire-editer"></a>
## La fenêtre du formulaire

Le formulaire s'ouvre en plein écran. Glissez les composants (champ texte, nombre, date, case à cocher, liste déroulante, boutons radio, groupe…) et réglez-les à droite : libellé, **clé**, obligatoire, valeurs, conditions d'affichage. La clé est le nom de la variable du processus que le champ remplit : `montant`, `categorie`. L'onglet **Aperçu** montre le formulaire tel que la personne le verra : **Envoyer** affiche les données qu'il remplirait, ou ses erreurs.

**Retour au diagramme** ou <kbd>Échap</kbd> range les changements dans le diagramme, en une étape annulable.

Une clé en double ou qui n'est pas un nom de variable (`1abc`, `mon-montant`) est signalée sous l'en-tête pendant l'édition. Dans l'**Aperçu**, la zone **Données d'essai** reçoit les variables du processus en JSON, par exemple `{ "lignes": [{ "id": 1, "name": "Repas" }] }`, puis **Appliquer** : tableaux, aperçus de document, options tirées d'une variable, conditions et textes s'en servent. Ces données restent dans la page, jamais dans le diagramme. L'aperçu ne charge aucun contenu externe (image d'un autre site, iframe, document) : un bandeau les nomme, ils s'afficheront dans l'application qui exécute le formulaire.

![La fenêtre du formulaire : la palette des composants à gauche, le formulaire Note de frais au centre avec Montant et Catégorie, les réglages du champ choisi à droite, et les onglets Modifier et Aperçu.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/fr-formulaire-editeur.webp)

*La fenêtre du formulaire, éditée avec form-js.*

<a id="formulaire-donnees"></a>
## Contrôle des données

Une branche qui teste `Montant > 500` lit la variable `montant`. Dès que le diagramme a un formulaire, la vérification avertit quand une passerelle ou une table de décision lit une donnée qu'aucun formulaire placé avant ne remplit : dans le moteur, elle serait vide. Sont lus le champ **Condition**, le libellé du flux, le FEEL et les entrées d'une table DMN liée. Le constat paraît sur le canevas, dans le rapport et dans `validate_diagram`.

<a id="formulaire-simulation"></a>
## Pendant la simulation

En [simulation de jetons](Simulation-et-carte-de-chaleur), le jeton s'arrête sur une tâche à formulaire, qui s'ouvre à droite. **Envoyer et continuer** garde vos réponses et relance le jeton, **Passer** le relance sans saisie. Les réponses choisissent les branches des passerelles exclusives : première condition vraie, sinon flux par défaut. Une passerelle dont les branches portent des réponses (« Transport », « Repas ») lit la variable qui porte son nom (`categorie` pour « Catégorie »), comme à l'[export pour Camunda](Export-pour-Camunda-(8-et-7)). Les réponses repartent de zéro à chaque réinitialisation.

![Simulation en cours : le jeton attend sur Saisir la note de frais, et le formulaire ouvert à droite propose Montant 742 et Catégorie Repas, avec les boutons Passer et Envoyer et continuer.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/fr-formulaire-simulation.webp)

*Le formulaire pendant la simulation : la réponse Repas envoie le jeton vers la vérification de la facture.*

<a id="formulaire-fichiers"></a>
## Fichiers et Camunda 8

Le formulaire voyage dans le .bpmn (`bpmnpilot:taskForm`). Pour Camunda 8, la tâche reçoit aussi `zeebe:formDefinition` avec l'identifiant du formulaire. **Formulaires des tâches (fichiers .form)**, dans Exporter, enregistre les formulaires en .form (ou en .zip s'il y en a plusieurs), à déployer avec le processus. **Exporter .form**, dans le groupe, en exporte un seul. Un fichier .form de Camunda Modeler s'importe depuis le groupe.

Un formulaire que form-js ne sait pas ouvrir (deux champs sur la même clé, composant d'une version plus récente) reste tel quel dans le diagramme : la fenêtre dit pourquoi et **Exporter .form** le rend pour le corriger. Un formulaire au texte abîmé porte la pastille **Illisible** ; le groupe propose **Exporter son texte** ou de le remplacer, <kbd>Ctrl</kbd>+<kbd>Z</kbd> rétablissant l'ancien.

<a id="formulaire-copilote"></a>
## Avec le co-pilote IA

> [!NOTE]
> « Rédige le formulaire de la tâche Saisir la note de frais : montant, catégorie (transport, repas, hébergement), date de la dépense et justificatif obligatoire. Reprends les variables que lisent les passerelles suivantes. »

Le co-pilote écrit le formulaire avec les clés que le processus lit ensuite. **✦ Relire avec le Co-pilote** lui fait vérifier un formulaire existant, sans le modifier.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.0). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
