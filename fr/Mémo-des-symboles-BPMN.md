Chaque symbole de la palette a un sens fixé par la norme. Ce mémo les présente par famille, puis croise les événements avec ce qui les déclenche. Les icônes sont celles de l'éditeur.

## Les familles

<table><thead><tr><th>Élément</th><th>Rôle</th></tr></thead><tbody><tr><th colspan="2">Participants</th></tr><tr><td>Pool</td><td>Un participant : une organisation, un client, un système. Chaque pool porte son propre processus.</td></tr><tr><td>Couloir</td><td>Un rôle, un service ou une personne à l'intérieur d'un pool. Il dit qui exécute les activités qu'il contient.</td></tr><tr><th colspan="2">Activités</th></tr><tr><td>Tâche</td><td>Une unité de travail qui n'est pas détaillée davantage.</td></tr><tr><td>Sous-processus</td><td>Un ensemble d'activités regroupées sous un nom, replié (signe +) ou déplié sur le canevas.</td></tr><tr><td>Activité d'appel</td><td>Lance un processus défini ailleurs, réutilisable par plusieurs diagrammes. Contour épais.</td></tr><tr><td>Sous-processus événementiel</td><td>Contour pointillé. Ne suit aucun flux : il démarre quand son événement de début se produit pendant le processus.</td></tr><tr><td>Transaction</td><td>Sous-processus à double contour dont les activités réussissent ou s'annulent ensemble.</td></tr><tr><td>Sous-processus ad hoc</td><td>Marqueur tilde. Ses activités s'exécutent dans l'ordre choisi par les participants, sans flux imposé.</td></tr><tr><th colspan="2">Passerelles</th></tr><tr><td>Exclusive</td><td>Une seule branche est suivie, selon une condition. En jonction, elle laisse passer chaque arrivée.</td></tr><tr><td>Parallèle</td><td>Toutes les branches partent en même temps. En jonction, elle attend toutes les arrivées.</td></tr><tr><td>Inclusive</td><td>Une ou plusieurs branches selon leurs conditions. En jonction, elle attend celles qui ont été lancées.</td></tr><tr><td>Basée sur les événements</td><td>Le premier événement qui se produit parmi ceux qui la suivent choisit la branche.</td></tr><tr><td>Complexe</td><td>Règle de séparation ou de jonction écrite librement, par exemple 3 réponses sur 5. Rare.</td></tr><tr><th colspan="2">Données et artefacts</th></tr><tr><td>Objet de données</td><td>Une information produite ou utilisée pendant une instance du processus : un formulaire, une facture.</td></tr><tr><td>Stock de données</td><td>Une base ou une application qui conserve l'information au-delà de l'instance.</td></tr><tr><td>Annotation</td><td>Un commentaire libre, relié à un élément. Il ne change pas le comportement.</td></tr><tr><td>Groupe</td><td>Un cadre pointillé qui regroupe visuellement des éléments, sans effet sur le flux.</td></tr><tr><th colspan="2">Flux</th></tr><tr><td>Flux de séquence</td><td>L'ordre d'exécution, à l'intérieur d'un même pool.</td></tr><tr><td>Flux conditionnel</td><td>Suivi seulement si sa condition est vraie (losange au départ).</td></tr><tr><td>Flux par défaut</td><td>Suivi quand aucune autre condition n'est vraie (trait au départ).</td></tr><tr><td>Flux de messages</td><td>Un échange entre deux pools, en pointillé. Jamais à l'intérieur d'un même pool.</td></tr></tbody></table>

## Types de tâche

Une petite icône en haut à gauche de la tâche dit qui ou quoi l'exécute :

- **Utilisateur** : une personne, dans une application
- **Manuelle** : une personne, sans application
- **Service** : un système, par appel automatique
- **Script** : un script exécuté par le moteur
- **Règle métier** : une décision, souvent une table DMN
- **Envoi** : envoie un message, puis continue
- **Réception** : attend un message

## Marqueurs

Un marqueur en bas au centre d'une activité précise comment elle s'exécute :

- **Boucle** : recommence tant qu'une condition le demande
- **Multi-instance parallèle** : une exécution par élément d'une liste, en même temps
- **Multi-instance séquentielle** : une exécution par élément, l'une après l'autre
- **Compensation** : annule le travail d'une activité déjà terminée
- **Ad hoc** : activités dans un ordre libre

<a id="matrice-evenements"></a>
## Matrice des événements

Un cercle simple pour le début, double pour un événement intermédiaire, épais pour la fin. Un symbole plein émet, un symbole creux attend. Le pointillé signale un événement non interruptif : l'activité ou le processus continue. Une case vide est une combinaison que la norme n'admet pas : la vérification la signale (règle `bpmnpilot/event-triggers`), et le co-pilote IA ne peut pas la créer.

<table><thead><tr><th rowspan="2">Déclencheur</th><th colspan="3">Début</th><th colspan="4">Intermédiaire</th><th rowspan="2">Fin</th></tr><tr><th>Processus</th><th>Sous-processus événementiel</th><th>Idem, non interruptif</th><th>Réception</th><th>Bordure</th><th>Bordure non interruptive</th><th>Émission</th></tr></thead><tbody><tr><th>Aucun<br><small>début ou fin sans déclencheur précis, étape franchie</small></th><td>●</td><td></td><td></td><td></td><td></td><td></td><td>●</td><td>●</td></tr><tr><th>Message<br><small>envoi ou réception d'un message adressé à un participant</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td></tr><tr><th>Minuteur<br><small>une date, un délai ou un cycle</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td></td><td></td></tr><tr><th>Conditionnel<br><small>une condition sur les données devient vraie</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td></td><td></td></tr><tr><th>Lien<br><small>renvoi d'une page à l'autre du même processus</small></th><td></td><td></td><td></td><td>●</td><td></td><td></td><td>●</td><td></td></tr><tr><th>Signal<br><small>une annonce diffusée à tous ceux qui l'écoutent</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td></tr><tr><th>Erreur<br><small>un échec métier qui interrompt l'activité</small></th><td></td><td>●</td><td></td><td></td><td>●</td><td></td><td></td><td>●</td></tr><tr><th>Escalade<br><small>un signalement à un niveau supérieur, sans forcément interrompre</small></th><td></td><td>●</td><td>●</td><td></td><td>●</td><td>●</td><td>●</td><td>●</td></tr><tr><th>Compensation<br><small>déclenche l'annulation d'un travail déjà fait</small></th><td></td><td>●</td><td></td><td></td><td>●</td><td></td><td>●</td><td>●</td></tr><tr><th>Annulation<br><small>annule une transaction</small></th><td></td><td></td><td></td><td></td><td>●</td><td></td><td></td><td>●</td></tr><tr><th>Terminaison<br><small>arrête tout le processus sur-le-champ</small></th><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td>●</td></tr><tr><th>Multiple<br><small>un seul des déclencheurs listés suffit</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td></tr><tr><th>Multiple parallèle<br><small>tous les déclencheurs listés sont requis</small></th><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td>●</td><td></td><td></td></tr></tbody></table>

---

<sub>Page générée depuis l'aide de l'éditeur (v1.4.8). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
