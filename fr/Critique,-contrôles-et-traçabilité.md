Autour de chaque réponse, le co-pilote montre ce qu'il a compris, ce que l'éditeur a vérifié et d'où vient le résultat.

![Panneau du co-pilote après une demande d'achat : trois points à clarifier marqués Bloquant, Important et Mineur, la réponse avec ses hypothèses, le rapport 6/6 contrôles réussis avec 1 correction demandée et 1 retenue, la ligne fournisseur, modèle, durée et date, le bouton Relancer depuis la même source et la ligne de destination au-dessus du champ.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.7/src/help/img/fr-ia-controles.webp)

*Points à clarifier, rapport de contrôle, traçabilité et destination, autour d'une réponse.*

- **Critique de la demande.** Avant de dessiner une description longue ou un fichier, le modèle relève ce qui est flou ou manque (acteurs, déclencheur, exceptions, délais), avec une gravité et la question à trancher. Il dessine aussitôt, en listant ses hypothèses. Répondez dans le message suivant pour affiner.
- **Rapport de contrôle.** Après chaque modification, l'éditeur vérifie le diagramme lui-même, sans IA, par six contrôles (tableau ci-dessous).
- **Autocorrection.** Si un contrôle échoue, le modèle corrige, deux tours au plus. Une correction qui n'améliore rien est annulée.
- **Traçabilité.** Fournisseur, modèle, durée, heure et fichiers joints sont notés sous chaque réponse. **Relancer depuis la même source** rejoue la demande, par exemple avec un autre modèle.
- **Destination.** Une ligne au-dessus du champ dit où part le message.

La critique et l'autocorrection coûtent des requêtes en plus. **Critique de la demande et autocorrection**, dans **Options**, les coupe.

| Contrôle | Signale par exemple |
| --- | --- |
| XML bien formé | balise non fermée, caractère interdit, document vide |
| Métamodèle BPMN 2.0 | élément ou attribut inconnu dans l'espace de noms BPMN, valeur illisible (les extensions d'autres outils sont acceptées) |
| Références et portées | identifiant en double ou introuvable, flux de séquence qui sort de son processus ou de son sous-processus, flux de messages à l'intérieur d'un même pool, événement en bordure accroché hors de son conteneur, flux par défaut qui ne part pas de sa passerelle, couloir qui cite un élément d'un autre processus |
| Diagramme (DI) | élément du modèle jamais dessiné, forme sans dimensions, flux avec moins de deux points, élément dessiné deux fois, dessin qui renvoie à un élément absent |
| Réimport bpmn-js | avertissement de bpmn-js en relisant le document, en plus de ceux déjà relevés par le métamodèle |
| bpmnlint | erreur des règles recommandées : élément isolé, début ou fin manquant, élément sans nom, passerelle superflue… (les avertissements sont comptés sans faire échouer le contrôle) |

<a id="controles-mcp"></a>
## Avec un agent MCP

En [version Docker](Version-Docker-et-son-serveur-MCP), comme en ligne avec un [agent local](Connecter-votre-agent-IA-(MCP)), `validate_diagram` rend le même rapport à un agent MCP, et le prompt `critique_description` fait la critique. L'agent n'a pas de boucle d'autocorrection : les règles que lui donne le serveur lui demandent d'appeler `validate_diagram` en fin de dessin.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.4.7). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
