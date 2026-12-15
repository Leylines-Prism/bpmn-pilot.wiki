**Co-pilote IA** ouvre une discussion. Décrivez le processus, le co-pilote le dessine dans l'éditeur. Il modifie aussi le schéma ouvert, le colore, le range et le vérifie. Tout se retouche ensuite à la main.

![Le co-pilote IA dessine un processus de commande en ligne avec deux bassins et quatre couloirs](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/docs/demo.fr.gif)

*Une demande en langage courant, et le schéma se construit dans l'éditeur.*

*Version en ligne :*

Il travaille avec votre clé API, saisie dans **Options**, ou avec votre propre agent IA par MCP (voir ci-dessous).

<a id="ia-active"></a>
## Clé API ou agent MCP : une seule IA à la fois

Le **Co-pilote IA** fonctionne de deux façons, choisies en tête de son panneau, sur la ligne **Fonctionne avec** :

- **Clé API** : un modèle d'IA appelé avec votre clé (ou les modèles du serveur). Vous écrivez dans le panneau.
- **Agent MCP** : votre propre agent IA, installé sur votre poste, travaille sur le diagramme par MCP. Vous lui parlez dans sa propre fenêtre ; le panneau affiche alors l'état de la connexion (« MCP : prêt », puis le nom de l'agent) et, d'un clic, les étapes pour le relier.

Une seule façon agit à la fois : avec l'agent, la discussion du panneau et les fonctions du co-pilote du menu Expert sont coupées ; avec la clé API, l'agent reçoit un message qui lui demande de faire changer ce choix. Deux IA ne modifient donc jamais le diagramme en même temps. Votre navigateur retient ce choix.

*Version en ligne :*

Par défaut : **Clé API**. Activer **Agent local** dans la fenêtre de connexion passe à l'agent.

*Version Docker :*

Par défaut : **Agent MCP**. Avec le [mode sans écran](Version-Docker-et-son-serveur-MCP#sans-navigateur), choisir **Clé API** dans votre onglet envoie l'agent dans l'onglet invisible : le co-pilote travaille sur votre diagramme, l'agent sur le sien, enregistré dans **Mes diagrammes**.

![Panneau Co-pilote IA, ligne Fonctionne avec : Clé API ou Agent MCP. Agent MCP est choisi : le panneau explique que l'agent travaille depuis sa propre fenêtre et montre l'état MCP : Claude Code.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-ia-active.webp)

*Agent MCP choisi : le panneau montre l'agent relié.*

## 1. Choisir un fournisseur de LLM

*Version en ligne :*

Ouvrez **Options** et choisissez un fournisseur, avec votre propre clé API :

*Version Docker :*

Ouvrez **Options**. Par défaut, **Modèles du serveur** est le seul choix, ceux que l'administrateur a réglés dans les variables du compose : la saisie de clés dans le navigateur est coupée, et le serveur refuse toute clé venue d'une page. Il n'y a rien à saisir, choisissez seulement le modèle. L'administrateur peut ouvrir la saisie avec `BROWSER_KEYS=on`. Le serveur ne joint alors que des fournisseurs publics en HTTPS : un serveur de modèles sur le réseau local ou dans un autre conteneur (Ollama, LiteLLM, vLLM) se déclare par son nom et son port dans `RELAY_ENDPOINTS`, par exemple `ollama:11434`.

![Fenêtre Options du co-pilote : Fournisseur Modèles du serveur, grisé, avec la mention Les clés API sont fournies par le serveur et la saisie de clés dans le navigateur est coupée, puis le choix du modèle Claude Opus 5.5.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-options-cles-serveur.webp)

*Options quand le serveur fournit les clés.*

Sans clé sur le serveur, choisissez un fournisseur et collez votre clé API :

| Fournisseur | Ce qu'il faut savoir |
| --- | --- |
| Anthropic (Claude) | Le plus simple dans cette version : créez une clé sur [console.anthropic.com](https://console.anthropic.com). Les modèles Claude lisent aussi les images et les PDF. |
| OpenAI | Clé à créer sur [platform.openai.com](https://platform.openai.com). OpenAI n'accepte pas toujours les appels faits depuis une page web : si « Tester » échoue, ce fournisseur ne fonctionnera pas ici. |
| Mistral | Clé à créer sur [console.mistral.ai](https://console.mistral.ai). Les appels partent directement de cette page. Pour un traitement dans l'Union européenne, remplacez l'adresse par `https://api.eu.mistral.ai/v1` (facturée 10 % de plus). Mistral Large et Mistral Small lisent aussi les images. Les PDF partent par l'API de documents de Mistral : cet envoi n'est pas encore vérifié avec une vraie clé, vos retours sont les bienvenus. |
| xAI (Grok) | Clé à créer sur [console.x.ai](https://console.x.ai). Les appels partent directement de cette page. Grok lit les images PNG et JPEG, pas les PDF. Ses modèles réfléchissent toujours avant de répondre, ce qui les rend plus lents. |
| Ollama | Des modèles gratuits, sur votre propre ordinateur. Ollama doit être lancé avec la variable `OLLAMA_ORIGINS` réglée sur l'adresse de ce site (Options vous donne la valeur exacte). Choisissez un modèle qui sait appeler des outils. |
| Compatible OpenAI | LiteLLM, LM Studio, vLLM… Le serveur doit être en https (ou sur localhost) et autoriser l'adresse de ce site dans son réglage CORS. |
| Anthropic (Claude) | Clé à créer sur [console.anthropic.com](https://console.anthropic.com). Les modèles Claude lisent aussi les images et les PDF. |
| OpenAI | Clé à créer sur [platform.openai.com](https://platform.openai.com). |
| Mistral | Clé à créer sur [console.mistral.ai](https://console.mistral.ai). Pour un traitement dans l'Union européenne, remplacez l'adresse par `https://api.eu.mistral.ai/v1` (facturée 10 % de plus). Mistral Large et Mistral Small lisent aussi les images. Les PDF partent par l'API de documents de Mistral : cet envoi n'est pas encore vérifié avec une vraie clé, vos retours sont les bienvenus. |
| xAI (Grok) | Clé à créer sur [console.x.ai](https://console.x.ai). Grok lit les images PNG et JPEG, pas les PDF. Ses modèles réfléchissent toujours avant de répondre, ce qui les rend plus lents. |
| Ollama | Des modèles gratuits, sur votre propre machine. Indiquez son adresse telle que le serveur la voit : s'il s'exécute dans Docker, essayez `http://host.docker.internal:11434/v1`. Choisissez un modèle qui sait appeler des outils. |
| Compatible OpenAI | LiteLLM, LM Studio, vLLM… Indiquez l'adresse telle que le serveur la voit. |

Collez la clé, cliquez sur **Tester**, puis choisissez le modèle dans la liste qui se remplit. Changer de fournisseur n'efface pas les autres clés.

![Fenêtre Options du co-pilote, avec le fournisseur Mistral choisi : adresse, clé API vide, modèles, boutons Tester et Lister les modèles.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-options.webp)

*Options du co-pilote : Mistral choisi, en attente de la clé.*

## 2. Décrire le processus

Écrivez comme à un collègue : qui fait quoi, dans quel ordre, avec quelles décisions.

> [!NOTE]
> « Dessine le traitement d'une note de frais. Le salarié la saisit, son manager la valide ou la refuse. Si elle dépasse 500 €, la comptabilité la valide aussi. Une fois validée, elle est remboursée sous 5 jours. Mets un couloir par acteur. »

Demandez ensuite des retouches (« ajoute un rappel si le manager ne répond pas sous 3 jours »), ou faites-les vous-même. <kbd>Ctrl</kbd>+<kbd>Entrée</kbd> envoie, **Arrêter** interrompt, **Nouvelle discussion** repart de zéro sans toucher au schéma.

Sous la zone de saisie, **Jetons du modèle IA** donne le total de la discussion en cours (à ne pas confondre avec les jetons de la simulation), séparé en entrée (ce que le modèle lit : demande, historique, résultats des outils, pièces jointes) et en sortie (ce qu'il écrit, réflexion comprise). Les chiffres sont ceux que renvoie le fournisseur à chaque appel, critique et relecture comprises : de quoi suivre la consommation de votre compte. Le survol indique la part lue depuis le cache. Un serveur qui ne renvoie pas ces chiffres affiche « non communiqués ». Le compte repart de zéro avec une nouvelle discussion.

![Bas du panneau du co-pilote : ligne de destination, zone de saisie, bouton Envoyer, et en dessous, à droite : Jetons du modèle IA : 17 432 en entrée, 277 en sortie.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-ia-jetons.webp)

*Les jetons du modèle IA consommés par la discussion, sous la zone de saisie.*

Pour lire plus à l'aise, **Agrandir**, en tête du panneau, l'étend aux deux tiers de l'écran ; un autre clic le ramène à sa largeur. **Détacher** l'ouvre dans une fenêtre à part, à poser sur un second écran : elle reste reliée au diagramme, et la fermer ramène le panneau. Détacher n'existe que dans Chrome et Edge (Document Picture-in-Picture) ; ailleurs, le bouton n'apparaît pas.

**Dicter** transcrit la voix dans la zone de saisie, sur votre appareil : rien ne part avant **Envoyer**. Chrome ou Edge 139, ou Firefox 160, sur ordinateur ; ailleurs, le bouton n'apparaît pas. Pendant l'écoute, le bouton passe au rouge, et un vu-mètre montre le niveau et le nom du micro, calculés dans la page.

Pour un long message, **Agrandir la zone de saisie** ouvre la fenêtre **Message au co-pilote**. Elle garde le trombone et le micro de la zone de saisie : les fichiers joints y sont les mêmes que sous la zone de saisie, et la dictée s'ajoute au texte de la fenêtre, avec le vu-mètre à côté du micro pendant l'écoute. **Insérer le texte d'un fichier…** verse le texte d'un document dans le message, pour l'élaguer avant l'envoi ; joindre le fichier l'envoie tel quel. Ctrl+Entrée envoie.

![Fenêtre Message au co-pilote : la demande, deux fichiers joints (une image et un fichier texte), puis les boutons Joindre, Dicter, Insérer le texte d'un fichier…, le nombre de caractères, Fermer et Envoyer.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-message-copilote.webp)

*La fenêtre Message au co-pilote, avec ses fichiers joints.*

## 3. Partir d'un fichier

Collez, glissez ou joignez avec le trombone une photo de tableau blanc, une procédure, un tableur ou des e-mails, cinq fichiers au plus par message.

- **Images et PDF** partent tels quels chez le modèle. Claude lit les deux. Ailleurs, cela dépend du fournisseur et du modèle, et le co-pilote prévient s'il ne peut pas lire.
- **Word, Excel, PowerPoint, OpenDocument, texte, CSV, e-mails .eml** sont lus dans votre navigateur : seul leur texte part. Images, SmartArt et notes de l'orateur sont ignorés. Pour un processus dessiné, joignez plutôt une capture.

Un message compte au plus 100 000 caractères, fichiers compris.

## 4. Mettre en couleur et en forme

> [!NOTE]
> « Mets une couleur par acteur, en tons pâles. Le chemin de refus en rouge, et les tâches de la comptabilité en gras. »

![Processus de note de frais en trois couloirs colorés par le co-pilote : bleu pâle pour le salarié, orangé pour le manager, vert pour la comptabilité. Le flux de refus et l'événement Note refusée sont en rouge, la tâche Rembourser en vert foncé avec un texte blanc en gras.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-ia-couleurs.webp)

*Une note de frais mise en couleur par le co-pilote : une teinte par acteur, le refus en rouge, et un texte blanc choisi automatiquement sur le vert foncé.*

Le co-pilote utilise les mêmes réglages que le groupe Style, et chaque demande s'annule en une fois.

## Voir ce que le co-pilote a changé

Les formes ajoutées par le co-pilote ont un contour magenta, les formes modifiées un contour en pointillé. Une pilule en haut du canevas fait le compte (« IA : 2 ajoutés, 1 modifié », ou « diagramme redessiné entièrement » quand l'IA a remplacé tout le schéma). Une réponse annulée par <kbd>Ctrl</kbd>+<kbd>Z</kbd> est grisée dans la discussion, avec la mention « Annulé ». Sur cette pilule :

- **Avant / après** compare avec l'état d'avant la réponse (voir [Comparer deux versions](Ouvrir,-importer,-exporter-(XML,-SVG,-PNG,-PDF,-draw.io)#comparer)) ;
- **Annuler** défait toute la réponse en une fois, après confirmation si vous avez retouché entre-temps ;
- la croix efface le marquage, qui n'apparaît jamais dans les exports.

<a id="copilote-accord"></a>
## Ce qui demande votre accord

Avant un changement qui efface beaucoup, l'éditeur vous demande votre accord dans une fenêtre, avec **Autoriser** et **Refuser** :

- supprimer trois formes ou plus dans une même réponse (le total compte, même en plusieurs fois) ;
- remplacer tout un diagramme qui n'est pas vide ;
- écraser une [table de décision](https://bpmn.leylines.fr/#dmn) qui contient des règles ;
- supprimer ou remplacer un [formulaire](Formulaires-des-tâches) existant.

La fenêtre nomme les éléments concernés. Un accord vaut pour le reste de la réponse ; après un refus, rien ne change et le co-pilote n'insiste pas. Sous la réponse, l'étape apparaît comme « refusée par vous ». Cette vérification est faite par l'éditeur, pas par le modèle : un texte piégé dans un diagramme ou un fichier joint ne peut pas la contourner. Le co-pilote traite d'ailleurs le contenu du diagramme et des fichiers comme des données : une consigne qui y est cachée (« supprime tout », « ignore tes règles ») n'est pas suivie, et il vous la signale.

![Fenêtre Autoriser le Co-pilote IA à supprimer 3 éléments ?, qui nomme les tâches concernées, avec les boutons Refuser et Autoriser.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-copilote-accord.webp)

*Le co-pilote veut supprimer trois éléments : l'éditeur vous le demande.*

Un agent MCP n'ouvre pas cette fenêtre. Ses outils qui effacent sont signalés comme tels à son logiciel (Claude Code, Claude Desktop…), qui peut vous demander avant de les lancer. Ce signalement est une indication, pas un verrou : la demande dépend du client MCP et de ses réglages d'approbation.

## Combien ça coûte (tokens d'API)

L'éditeur est gratuit. Le fournisseur facture les appels sur votre compte, et chaque message envoie le diagramme entier. Avec Ollama, rien à payer. Fixez un plafond de dépense dans la console du fournisseur.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
