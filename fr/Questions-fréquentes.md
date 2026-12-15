<details>
<summary>Puis-je relier claude.ai, ChatGPT ou Le Chat dans le navigateur ?</summary>

Non. Ces assistants s'exécutent sur les serveurs de leur éditeur, qui ne peuvent joindre ni votre ordinateur ni un serveur privé. Le relais local n'écoute que sur votre ordinateur. Ils ne savent pas non plus envoyer le jeton `MCP_TOKEN`, et cette version n'est pas faite pour être publiée sur internet. Prenez l'application de bureau de votre assistant (Claude Desktop…) ou un agent installé sur votre poste (Claude Code, Cursor, GitHub Copilot dans VS Code). Le [co-pilote IA](Co-pilote-IA) reste disponible dans la page.

</details>

<details>
<summary>Faut-il créer un compte ?</summary>

*Version en ligne :*

Non. Seul le co-pilote IA demande une clé API chez un fournisseur. Un agent MCP garde son propre abonnement, sans clé dans la page.

*Version Docker :*

Non. Seul le co-pilote IA demande une clé API, sur le serveur ou dans Options (seulement si le serveur n'en fournit pas). Un agent MCP garde son propre abonnement.

</details>

<details>
<summary>Puis-je utiliser l'éditeur sans l'IA ?</summary>

Oui : dessin, vérification, simulation, enregistrement et exports fonctionnent sans clé.

</details>

<details>
<summary>Mes diagrammes ont disparu. Que s'est-il passé ?</summary>

*Version en ligne :*

Ils ne sont que dans votre navigateur, sur votre appareil : absents ailleurs, en navigation privée ou après un effacement des données du site. Exportez en .bpmn ce que vous voulez garder.

*Version Docker :*

Ceux de **Ce navigateur** ne s'affichent que dans votre navigateur, et pas en navigation privée ni après un effacement des données du site. Ceux du Serveur s'ouvrent partout.

</details>

*Version en ligne :*

<details>
<summary>« Tester » échoue avec OpenAI.</summary>

OpenAI refuse parfois les appels faits depuis une page web. Prenez un autre fournisseur, ou la version Docker, qui passe par son serveur.

</details>

*Version en ligne :*

<details>
<summary>Mon agent MCP ne dessine pas.</summary>

Vérifiez que le Co-pilote IA fonctionne avec l'[agent MCP](Co-pilote-IA#ia-active), que **Agent local** est activé dans la fenêtre de connexion, et que l'agent est lancé : c'est lui qui démarre le relais. Si la fenêtre reste « En attente du relais », redémarrez l'agent. S'il signale que le port 3333 est déjà pris, un autre agent exécute déjà le relais : fermez-le. Dans Chrome ou Edge, l'accès au réseau local refusé se rétablit par le cadenas de la barre d'adresse.

</details>

*Version Docker :*

<details>
<summary>Mon agent MCP ne dessine pas.</summary>

Vérifiez que le Co-pilote IA fonctionne avec l'[agent MCP](Co-pilote-IA#ia-active). L'agent dessine dans le dernier onglet de l'éditeur utilisé : gardez-le ouvert, ou passez au [mode sans écran](Version-Docker-et-son-serveur-MCP#sans-navigateur). Dans le panneau du co-pilote, l'état doit indiquer « MCP : prêt », puis le nom de l'agent dès qu'il se connecte (« MCP : Claude Code »). Un clic redonne l'adresse et les réglages.

Une erreur 401 « MCP is closed » veut dire que l'éditeur est servi sous un autre nom que localhost, sans jeton. Générez un jeton dans **Connecter un agent**, mettez-le dans `MCP_TOKEN`, relancez, et recollez le réglage dans l'agent.

</details>

<details>
<summary>Un export vers le serveur, ou un enregistrement dans Mes diagrammes, échoue.</summary>

Le serveur ne peut pas écrire dans son dossier de données, que le message nomme. Le service `data-init` le prépare à chaque démarrage. Si l'erreur persiste, le dossier appartient à un autre utilisateur que celui du serveur (1000, ou `PUID` et `PGID`) : voir `docker compose logs mcp`.

</details>

<details>
<summary>Comment vérifier ce que sait faire mon modèle ?</summary>

`docker compose exec mcp node mcp/check-providers.js` essaie chaque modèle du serveur : réponse, appel d'outil, image, PDF. La commande sépare une erreur de réglage d'une limite du modèle, pour quelques centaines de jetons par modèle.

</details>

<details>
<summary>Le co-pilote a dessiné quelque chose d'inattendu.</summary>

**Annuler**, sur la pilule, défait toute la réponse. Ou demandez la correction en quelques mots. Une description précise (acteurs, décisions, cas d'erreur) et un modèle plus puissant donnent un meilleur résultat.

</details>

<details>
<summary>Puis-je ouvrir mes fichiers dans un autre outil BPMN ?</summary>

Oui : Camunda Modeler, Bizagi, Signavio et tout outil conforme à BPMN 2.0.

</details>

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
