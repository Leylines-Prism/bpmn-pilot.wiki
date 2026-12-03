Autour de chaque réponse, le co-pilote montre ce qu'il a compris, ce que l'éditeur a vérifié et d'où vient le résultat.

![Panneau du co-pilote après une demande d'achat : trois points à clarifier marqués À trancher, Important et Mineur, chacun avec son hypothèse retenue, la réponse, la ligne des étapes, le rapport 7/7 contrôles réussis, la relecture par rapport à la demande sans écart relevé, la ligne fournisseur, modèle, durée et date, le bouton Relancer avec et le choix du modèle, et la ligne de destination au-dessus du champ.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-ia-controles.webp)

*Points à clarifier, rapport de contrôle, traçabilité et destination, autour d'une réponse.*

- **Critique de la demande.** Avant de dessiner une description longue ou un fichier, le modèle relève ce qui est flou ou manque (acteurs, déclencheur, exceptions, délais). Il connaît le diagramme ouvert et la fin de la discussion : une demande de modification n'est pas jugée incomplète. Repliée, la critique tient en une ligne (« 3 points à clarifier, dont 1 à trancher ») ; **Afficher** donne chaque point, avec sa gravité (*À trancher*, *Important*, *Mineur*), la question et l'hypothèse retenue. Le diagramme est dessiné avec ces hypothèses : répondez dans le message suivant pour en changer une.
- **Étapes.** Sous la réponse, une ligne résume ce que le co-pilote a fait (« dessin d'ensemble · mise en page »). Un clic donne le détail, et l'erreur technique d'une étape refusée par l'éditeur, ou la mention d'une étape [que vous avez refusée](Co-pilote-IA#copilote-accord). Pendant le travail, la ligne d'état dit l'étape en cours et le temps écoulé.
- **Rapport de contrôle.** Après chaque modification, l'éditeur vérifie le diagramme lui-même, sans IA, par sept contrôles (tableau ci-dessous). Les avertissements de bpmnlint s'affichent en orange (« 7/7 contrôles réussis · 1 avertissement ») ; un clic sur un élément cité le montre sur le canevas.
- **Suites.** Une table de décision écrite par le co-pilote s'ouvre avec **Ouvrir la table**, un fichier exporté se télécharge avec **Télécharger**, sous la réponse.
- **Autocorrection.** Si un contrôle échoue, le modèle corrige, deux tours au plus. Une correction qui n'améliore rien est annulée.
- **Relecture par rapport à la demande.** Une fois le dessin fini, le même modèle relit le diagramme à partir de vos seuls mots, sans le reste de la conversation, et liste les écarts : étape oubliée, étape non demandée, sorties d'une décision, rôle dans le mauvais couloir. Demandez « corrige les écarts » pour les corriger. Mêmes conditions que la critique : un message d'au moins 280 caractères ou un fichier joint.
- **Traçabilité.** Fournisseur, modèle, durée, heure et fichiers joints sont notés sous chaque réponse. **Relancer avec** rejoue la demande avec le modèle choisi à côté ; la nouvelle réponse porte la mention « Relance ».
- **Destination.** Une ligne au-dessus du champ dit où part le message.

La critique, l'autocorrection et la relecture coûtent des requêtes en plus. **Critique de la demande, autocorrection et relecture**, dans **Options**, les coupe.

| Contrôle | Signale par exemple |
| --- | --- |
| Fichier lisible (XML bien formé) | balise non fermée, caractère interdit, document vide |
| Éléments BPMN valides (métamodèle BPMN 2.0) | élément ou attribut inconnu dans l'espace de noms BPMN, valeur illisible (les extensions d'autres outils sont acceptées) |
| Liens entre éléments (références et portées) | identifiant en double ou introuvable, flux de séquence qui sort de son processus ou de son sous-processus, flux de messages à l'intérieur d'un même pool, événement en bordure accroché hors de son conteneur, flux par défaut qui ne part pas de sa passerelle, couloir qui cite un élément d'un autre processus |
| Chaque élément dessiné (DI) | élément du modèle jamais dessiné, forme sans dimensions, flux avec moins de deux points, élément dessiné deux fois, dessin qui renvoie à un élément absent |
| Se rouvre dans l'éditeur (réimport bpmn-js) | avertissement de bpmn-js en relisant le document, en plus de ceux déjà relevés par le métamodèle |
| Règles de modélisation (bpmnlint) | erreur des règles recommandées : élément isolé, début ou fin manquant, élément sans nom, passerelle superflue… (les avertissements sont comptés sans faire échouer le contrôle) |
| Dessin lisible (chevauchements, étiquettes et tracé des flux) | deux formes qui se chevauchent ; en avertissements, sans faire échouer le contrôle : étiquette posée sur une forme ou sur une autre étiquette, étiquette coupée par le bord d'un pool, d'un couloir ou d'un sous-processus déplié, flux qui traverse une étiquette, y compris la sienne, flux qui passe sous une forme qui n'est ni sa source ni sa cible, deux flux tracés l'un sur l'autre, tronçon de flux en biais, flux de séquence vers la gauche qui ne revient pas en arrière (boucle), deux flux qui partent d'une tâche ou d'un événement, ou y arrivent, au même point, plus de 50 tâches, événements et passerelles sur un même niveau (au-delà, regroupez des étapes dans des sous-processus repliés) |

<a id="controles-mcp"></a>
## Avec un agent MCP

En [version Docker](Version-Docker-et-son-serveur-MCP), comme en ligne avec un [agent local](Connecter-votre-agent-IA-(MCP)), `validate_diagram` rend le même rapport à un agent MCP, le prompt `critique_description` fait la critique, et `review_against_request` la relecture par rapport à la demande. L'agent n'a pas de boucle d'autocorrection : les règles que lui donne le serveur lui demandent d'appeler `validate_diagram` en fin de dessin.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.2). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
