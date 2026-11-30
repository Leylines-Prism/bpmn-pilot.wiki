*Version en ligne :*

L'éditeur existe aussi en version Docker, sur votre machine ou votre réseau. Le dessin, le co-pilote IA et les outils donnés à un agent MCP y sont les mêmes qu'ici. Elle ajoute la souveraineté de vos données, et :

*Version Docker :*

Par rapport à la version en ligne, cette version ajoute :

- des clés API sur le serveur, jamais dans le navigateur ;
- tous les fournisseurs, OpenAI compris ;
- des enregistrements et des exports sur le serveur, retrouvés depuis tout navigateur ;
- un serveur MCP intégré, sans relais à installer à côté de l'agent : Claude Code, Claude Desktop ou GitHub Copilot dans VS Code dessinent dans l'éditeur ouvert, mettent en forme, rangent, annulent ; l'état MCP du panneau Co-pilote IA donne l'adresse et les réglages à coller ;
- le mode sans écran, où l'agent travaille sans onglet ouvert.

Le serveur MCP s'adresse aux agents installés sur un poste ou un serveur de votre réseau. Les assistants utilisés dans un onglet du navigateur (claude.ai, ChatGPT, Le Chat…) ne peuvent pas le joindre : voir les [questions fréquentes](Questions-fréquentes).

Le serveur MCP donne aussi à l'agent des règles de modélisation et des prompts prêts à l'emploi, dans son menu de prompts ou en commandes (`/mcp__bpmn-pilot__review_diagram` dans Claude Code) : `model_process`, `model_collaboration`, `review_diagram`, `tidy_diagram`, `critique_description`, `review_against_request`, `add_agent_step`, `write_user_stories`, `apply_modeling_practices` (guide plus long, rédigé à partir des idées des [Camunda Best Practices](https://docs.camunda.io/docs/components/best-practices/modeling/creating-readable-process-models/) : au-delà du chemin nominal, situations courantes, identifiants pour un moteur, politiques de résultat DMN), et pour le [mode Expert](Activer-le-mode-Expert) `propose_probabilities`, `rate_ai_potential`, `analyze_process`, `assess_compliance`, `model_from_event_log`, `fill_decision_table`. Les [exemples de prompts](Exemples-de-prompts) conviennent aussi.

Avec Claude Code, le plugin `bpmn-pilot-docker` règle la connexion et ajoute une compétence (skill) qui enchaîne ces étapes : relecture de la demande, dessin, contrôle, comparaison du dessin à la demande. La fenêtre **Connecter un agent** donne la commande, avec l'adresse du serveur et le jeton.

<a id="sans-navigateur"></a>
## Sans navigateur ouvert (mode sans écran)

Par défaut, l'agent dessine dans un onglet ouvert de l'éditeur. Avec `docker-compose.headless.yml` à la place de `docker-compose.image.yml` (voir le README), il n'en a pas besoin : le service `renderer`, un Chromium sans écran isolé d'Internet et des clés API, ouvre l'éditeur dans un onglet invisible, fermé après 5 minutes sans appel. Le diagramme est enregistré dans **Mes diagrammes**, sous un nom comme « Agent 2026-11-28 14h05 », et l'agent le retrouve à l'appel suivant, même après cette fermeture. Sans onglet ouvert, les documents suivent la langue des libellés du diagramme.

Si vous ouvrez l'éditeur pendant ce temps, un bandeau le signale. **Ouvrir** charge le diagramme dans votre onglet, et l'agent y poursuit son travail ; sans ce clic, il ne touche jamais à votre diagramme. Si votre onglet utilise le co-pilote par clé API, l'agent reste dans l'onglet invisible : chaque IA a son diagramme. Avec l'option `returnFile`, `export_diagram` renvoie le fichier à l'agent.

![Bandeau en haut du canevas : L'agent dessine « Agent 2026-11-29 10h10 » sans éditeur ouvert, avec un bouton Ouvrir et une croix.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.1/src/help/img/fr-bandeau-agent.webp)

*Le bandeau qui annonce un diagramme dessiné sans éditeur ouvert.*

## Vos fichiers dans la version Docker

Le serveur range tout dans `bpmn-data`, à côté de son fichier compose (ou dans `BPMN_DATA_DIR`) :

- `diagrams` : un .bpmn par diagramme de **Mes diagrammes**. Un .bpmn copié ici apparaît dans la liste. Laissez en place le fichier caché `.index.json`.
- `exports` : les exports vers le serveur. Rien n'est écrasé : un second `Mon processus.pdf` devient `Mon processus (2).pdf`.

Pour sauvegarder ce dossier, chiffré, et le restaurer, voir le [guide de sauvegarde](https://github.com/Leylines-Prism/bpmn-pilot/blob/main/docs/backup.fr.md).

<a id="docker-reseau"></a>
## Accès depuis vos autres appareils (réseau)

La version Docker n'a pas de comptes utilisateurs. Seul l'accès des agents (`/mcp`) demande un jeton, `MCP_TOKEN`. Les pages, le co-pilote IA (`/chat`) et les diagrammes enregistrés (`/diagrams`) vérifient seulement l'origine de la requête : cela arrête une page web étrangère, pas un programme qui écrit ses propres en-têtes. Quiconque atteint le serveur peut donc lire, modifier ou supprimer les diagrammes enregistrés, et utiliser les clés API du serveur. Si le serveur accepte les clés saisies dans le navigateur (`BROWSER_KEYS=on`, coupé par défaut), il appelle aussi l'adresse de fournisseur donnée par la page : un fournisseur public en HTTPS, ou une adresse de votre réseau déclarée dans `RELAY_ENDPOINTS` (pour Ollama). `RELAY_MODE=strict` limite ces adresses à celles déclarées. Il ne vaut que pour ce relais, ni pour les fournisseurs réglés dans le compose, choisis par l'administrateur, ni pour le reste du trafic du serveur : ce n'est pas un pare-feu.

Le serveur fixe aussi des limites, réglables dans le compose (`0` les coupe) : 4 conversations du co-pilote à la fois (`CHAT_MAX_CONCURRENT`), 30 requêtes par minute et par adresse (`CHAT_RATE_LIMIT`), 500 diagrammes (`DIAGRAMS_MAX_COUNT`), 1 Go pour les diagrammes et leurs versions (`STORAGE_MAX_MB`) et 1 Go pour les exports (`EXPORTS_MAX_MB`). Au-delà, la demande est refusée avec un message, et rien n'est supprimé pour faire de la place. Ce sont des plafonds vérifiés par l'application avant chaque écriture, pas des quotas disque stricts : deux enregistrements au même instant peuvent passer tous les deux. Pour une limite ferme, donnez au dossier de données son propre volume ou un quota disque.

Toute personne qui atteint le serveur est considérée comme autorisée : le réseau est la frontière de confiance, et il n'y a pas d'accès invité. `MCP_TOKEN` protège `/mcp` seulement. Choisissez le réseau selon l'usage :

- Usage personnel : la machine seule (`127.0.0.1`, réglage par défaut).
- Petite équipe : un réseau privé, avec des règles d'accès (ACL) qui limitent le serveur aux personnes et aux appareils autorisés.
- Accès à distance : un VPN ou un tunnel chiffré, limité lui aussi aux personnes et aux appareils autorisés.

> [!NOTE]
> **Ne l'exposez pas sur Internet**, ni par un port ouvert, ni par un proxy ouvert à tous.

L'installation est décrite dans le [README du projet](https://github.com/Leylines-Prism/bpmn-pilot#readme).

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.1). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
