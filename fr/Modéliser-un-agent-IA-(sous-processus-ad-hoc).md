BPMN 2.0 a déjà la forme d'une étape confiée à un agent IA : le sous-processus ad hoc, dont les activités ne sont pas reliées. Celui qui l'exécute choisit lesquelles lancer. Pour un agent, ce sont ses outils.

1. Sélectionnez une tâche. Dans le groupe **Agent IA**, cochez **Étape d'agent IA** : elle devient un sous-processus ad hoc marqué **Agent IA**.
2. Placez à l'intérieur une tâche par outil, sans flux ni début ni fin.
3. Décrivez dans la documentation ce que l'agent décide seul et ce qui lui est interdit.
4. **Compléter le motif** ajoute ce qui manque : une revue humaine juste après l'étape, et une minuterie en bordure qui mène à un traitement manuel.

![Le sous-processus ad hoc Qualifier la demande, marqué de la pastille Agent IA, avec trois tâches de service à l'intérieur : Lire les pièces jointes, Consulter le fichier client, Calculer le score. Après lui, la tâche utilisateur Revoir la proposition de l'agent ; en bordure, une minuterie Délai dépassé mène à Traiter à la main. À droite, le groupe Agent IA du panneau, case cochée, avec la mention Revue et sortie en place.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.4.8/src/help/img/fr-agent-ia.webp)

*Une étape d'agent IA complétée : ses outils, la revue par une personne et la sortie sur délai.*

La [vérification](Vérifier-et-ranger) signale une étape sans revue humaine ou sans sortie de secours (règles `bpmnpilot/agent-review` et `bpmnpilot/agent-escalation`). Le marquage tient dans l'attribut `bpmnpilot:agent` : les autres outils voient un sous-processus ad hoc ordinaire.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.4.8). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
