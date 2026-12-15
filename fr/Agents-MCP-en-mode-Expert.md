En [version Docker](Version-Docker-et-son-serveur-MCP), comme en ligne avec un [agent local](Connecter-votre-agent-IA-(MCP)), un agent MCP dispose aussi de ces outils, que le mode Expert soit allumé ou non dans l'onglet :

- `get_process_report` : le rapport en Markdown, avec ou sans 100 instances simulées ;
- `update_elements` : documentation, personne assignée, systèmes, RACI, potentiel d'IA, risques, contrôles et exigences, récits utilisateur et critères d'acceptation, probabilités, identifiants lisibles (`newId`), et la fiche d'identité du processus sur la racine du diagramme ;
- `export_diagram` : en plus du diagramme, le rapport, les fiches de procédure, la page de documentation, la matrice RACI, les récits, les décisions, les formulaires et les fichiers pour Camunda ;
- `set_report_commentary` : l'analyse du processus ;
- `get_decisions`, `set_decision_table`, `link_decision`, `test_decision` : les tables de décision ;
- `get_task_forms`, `set_task_form` : les formulaires des tâches, les variables qu'ils remplissent et le contrôle des données ;
- `load_event_log`, `map_log_activities`, `apply_log_frequencies`, `check_conformance`, `get_log_summary` : le journal d'événements, sans jamais rendre un nom de dossier ou de ressource.

Six prompts MCP reprennent ces fonctions : `propose_probabilities`, `rate_ai_potential` et `analyze_process` envoient la même demande que **Proposer les probabilités**, **Quelles activités confier à l'IA ?** et **Analyse du Co-pilote** ; `assess_compliance` rédige risques, contrôles et exigences ; `model_from_event_log` dessine le processus à partir d'un journal ; `fill_decision_table` envoie la même demande que **Remplir avec le Co-pilote**, dans la [fenêtre de décision](Tables-de-décision-(DMN)#dmn-copilote).

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
