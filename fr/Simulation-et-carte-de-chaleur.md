**Simulation** place un bouton de lecture sur chaque événement de début. Un clic lance un jeton le long des flux ; aux passerelles exclusives, vous choisissez le chemin, ou le [pilote automatique](Simulation-et-carte-de-chaleur#pilote-auto). La glissière en bas du canevas règle la vitesse, le journal liste les étapes. Le canevas est verrouillé, et les commandes du co-pilote du menu Expert grisées, jusqu'à **Arrêter la simulation**.

Un jeton marque l'endroit où en est une instance du processus, c'est-à-dire une exécution réelle, comme une commande. Une divergence parallèle donne plusieurs jetons à la même instance.

![Un jeton parcourt le processus d'achat, à 0,5× puis à 3×](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/docs/token-simulation.fr.gif)

*Un jeton ralenti puis accéléré avec la glissière de vitesse.*

![Simulation en cours : un jeton est sur la première tâche, et le bouton de la passerelle choisit le chemin.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-simulation.webp)

*Une simulation en cours : le jeton avance de tâche en tâche.*

<a id="probabilites"></a>
## Probabilités des branches

Sur un flux qui sort d'une passerelle, le champ **Probabilité (%)** du groupe **Simulation de jetons** fixe sa part. Les flux sans valeur se partagent le reste. Sur une passerelle inclusive, chaque flux est tiré selon sa propre probabilité.

**Proposer les probabilités** les demande au co-pilote, d'après les libellés et la documentation. Ses valeurs portent « Proposée par le Co-pilote IA, à revoir » jusqu'à ce que vous les modifiiez ou cochiez **Valider la valeur du Co-pilote**. La valeur est écrite dans l'attribut `bpmnpilot:probability`.

<a id="pilote-auto"></a>
## Pilote automatique des passerelles

**Pilote auto**, dans le cadre de la vitesse, laisse chaque passerelle choisir sa branche à l'arrivée d'un jeton, comme [Lancer N instances](Simulation-et-carte-de-chaleur#carte-chaleur) : selon les probabilités des flux, ou la [table de décision](Tables-de-décision-(DMN)) qui précède. Une passerelle inclusive prend chaque branche selon sa probabilité, au moins une. Plusieurs instances à la suite montrent la répartition réelle, visible sur la carte de chaleur. Un clic sur le bouton d'une passerelle force la branche jusqu'au jeton suivant. Éteint par défaut ; le choix est retenu dans votre navigateur.

![Simulation avec le bouton Pilote auto allumé dans le cadre de la vitesse : la passerelle a choisi sa branche, colorée, l'autre est grisée.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-pilote-auto.webp)

*Le pilote automatique choisit la branche à chaque jeton.*

<a id="objectifs"></a>
## Objectifs du processus

Dans le même groupe, un objectif se pose sur ce qu'il mesure : la part des instances qui finissent sur un **événement de fin** (au moins 80 % acceptées), ou le nombre de passages pour 100 instances sur une **activité** (au plus 15 demandes de pièces). Après une simulation, le [rapport](Rapport-de-processus) dit s'il est atteint.

![Groupe Simulation de jetons du panneau Processus pour l'événement de fin Service en production : Objectif, part des instances (%) à 80, et L'objectif est un minimum (au moins).](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-objectif.webp)

*Un objectif sur un événement de fin.*

<a id="carte-chaleur"></a>
## Carte de chaleur

La carte colore chaque élément et chaque flux selon le nombre de jetons passés, du bleu pâle au rouge. Elle montre les chemins jamais pris, les étapes où passe presque tout, et les boucles de reprise.

1. Lancez la simulation et activez **Carte de chaleur**, dans le cadre de la vitesse.
2. **Couverture :** lancez quelques jetons en variant les chemins. Ce qui reste en gris pointillé n'est jamais atteint.
3. **Répartition :** réglez les probabilités, saisissez un nombre d'instances (jusqu'à 10 000) et cliquez sur **Lancer**. Le calcul est immédiat.
4. Lisez les pastilles : « 31 · 31 % » donne les passages et la part des instances, « 131 · 1,3× » signale une boucle.
5. **Blocages :** une pastille rouge « 47 bloquées » sur une convergence compte les instances qui n'ont jamais pu finir. Un jeton y attend une branche qui n'a pas été prise, par exemple une convergence parallèle placée derrière une divergence exclusive. La légende en donne le total, et le [rapport](Rapport-de-processus) en fait un constat d'erreur avec l'axe d'amélioration.

Après une tâche de règle métier liée à une [table de décision](Tables-de-décision-(DMN)), une passerelle sans probabilité répartit les instances selon les règles de la table. La carte compte des passages, pas des durées ni des coûts. Le rapport en PDF la reprend tant que le diagramme ne change pas.

![La probabilité d'une branche dans le panneau Processus, puis la carte de chaleur après 200 instances](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/docs/heatmap.fr.gif)

*Une probabilité posée sur une branche, puis 200 instances calculées en une fois.*

![Carte de chaleur après 100 instances sur l'achat interne : la vérification du budget en rouge, passée plus d'une fois par instance, les branches moins empruntées en jaune, avec la pastille de chaque activité et la légende.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-carte-chaleur.webp)

*La carte après 100 instances : la vérification du budget, en rouge, est l'activité la plus sollicitée.*

![Carte de chaleur après 100 instances sur un processus où une divergence exclusive mène à une convergence parallèle : pastille rouge 100 bloquées sur la convergence, et Expédier en gris pointillé, jamais atteint.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-instances-bloquees.webp)

*Une convergence parallèle derrière une divergence exclusive : aucune instance ne finit.*

![La carte de chaleur après 1 000 instances : Réaliser le site survey en rouge, repassé à cause de la boucle des réserves.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-exemple-simulation.webp)

*La carte de chaleur après 1000 jetons.*

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.2). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
