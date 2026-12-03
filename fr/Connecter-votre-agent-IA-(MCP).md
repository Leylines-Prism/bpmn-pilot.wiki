*Version en ligne :*

Votre propre agent IA, installé sur votre ordinateur (Claude Desktop, Claude Code, Cursor, GitHub Copilot dans VS Code…), lit et dessine dans le diagramme ouvert dans votre onglet, avec les mêmes outils et les mêmes prompts que dans la [version Docker](Version-Docker-et-son-serveur-MCP). Il passe par un relais local, `bpmn-pilot-mcp`, qu'il lance lui-même : le diagramme va de l'agent à l'onglet sans autre serveur, et le relais n'écrit rien sur le disque.

**À ne pas confondre avec le [Co-pilote IA](Co-pilote-IA).** Le Co-pilote est intégré à la page et appelle le fournisseur avec la clé API saisie dans **Options**. L'agent MCP est votre propre assistant, avec son abonnement, son modèle et son contexte (messagerie, documents, mémoire) : aucune clé API n'est saisie dans la page.

1. Ouvrez le **Co-pilote IA**, choisissez **Agent MCP**, cliquez sur l'état **MCP** et choisissez votre agent. Claude Desktop : **Télécharger bpmn-pilot.mcpb**, puis double-clic sur le fichier, sans Node.js à installer. Autres agents : copiez la ligne ou le bloc proposé dans leurs réglages MCP (Node.js 20 ou plus).
2. Activez **Agent local** (s'il n'est pas déjà choisi, le co-pilote passe à [Agent MCP](Co-pilote-IA#ia-active)). Jusque-là, la page n'ouvre aucune connexion vers votre ordinateur. Chrome et Edge demandent une fois d'autoriser l'accès au réseau local : acceptez.
3. Demandez à votre agent : « Décris le diagramme ouvert dans BPMN Pilot. » Le bouton passe à « MCP : » suivi du nom de l'agent.

![Fenêtre Connecter un agent : choix de l'agent (Claude Desktop, Claude Code, VS Code, Cursor), bouton Télécharger bpmn-pilot.mcpb et interrupteur Agent local, qui relie votre onglet au relais de votre ordinateur.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-agent-local.webp)

*La fenêtre Connecter un agent de la version en ligne.*

L'agent travaille dans le dernier onglet utilisé : gardez-le ouvert. Un export (BPMN, PNG, SVG, PDF, Word, Excel, rapport…) revient directement à l'agent, ou attend derrière **Télécharger**. Safari bloque la connexion d'une page HTTPS vers votre ordinateur : utilisez Chrome, Edge ou Firefox. Ce qui circule : [Confidentialité](Confidentialité). Les assistants utilisés dans un onglet du navigateur (claude.ai, ChatGPT, Le Chat…) s'exécutent sur les serveurs de leur éditeur et ne peuvent pas joindre votre ordinateur : prenez leur application de bureau, ou un agent comme Claude Code.

Avec Claude Code, le plugin BPMN Pilot règle la même connexion et ajoute une compétence (skill) de modélisation : elle relit la demande, dessine, contrôle et compare le dessin à la demande, et lit au besoin le même guide que `apply_modeling_practices`. Dans un terminal : `claude plugin marketplace add Leylines-Prism/bpmn-pilot && claude plugin install bpmn-pilot@bpmn-pilot`. La fenêtre **Connecter un agent** donne la commande.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.2). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
