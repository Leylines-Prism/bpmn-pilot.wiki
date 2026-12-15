Le rapport fait du diagramme un document lisible sans outil BPMN, et une revue de modélisation. Dans le menu Expert, sous l'intitulé Rapport de processus, **PDF**, **Markdown** ou **Word**. Il contient :

- les chiffres clés et le diagramme, avec chaque élément en cause entouré ;
- les constats : **Erreur** en rouge, **Avertissement** en orange, **À compléter** en jaune, et leur source ;
- les axes d'amélioration par priorité, et les [objectifs](Simulation-et-carte-de-chaleur#objectifs) atteints ou non ;
- après une simulation, la carte de chaleur et ses chiffres, et les instances bloquées sur une convergence ;
- les sept [contrôles](Critique,-contrôles-et-traçabilité), les [tables de décision](Tables-de-décision-(DMN)), les activités par couloir et la séquence complète.

Il signale ce qui manque : passerelles sans question, flux sans réponse, activités sans documentation. Il s'enrichit de ce que vous renseignez, comme la [fiche d'identité](Risques,-contrôles-et-exigences-(conformité)#fiche-identite), le RACI, le potentiel d'IA et les risques. Le document Word se reprend aux couleurs de votre organisation.

**Analyse du Co-pilote** lui demande une lecture du processus : il lance 100 instances, lit le rapport et enregistre une synthèse (goulots, chemins rares, risques, pistes), reliée aux éléments. L'analyse est gardée dans le fichier .bpmn, et le rapport la présente signée du modèle et datée, à valider. Il prévient si le diagramme a changé depuis.

![Le rapport de processus en PDF depuis le menu Expert, puis ses quatre pages](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/docs/process-report.fr.gif)

*Depuis le menu Expert, puis les quatre pages du PDF.*

![Première page du rapport de processus : chiffres clés, diagramme aux éléments entourés de couleur, et tableau des constats en orange et jaune.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-rapport-processus.webp)

*Première page du rapport : chiffres clés, diagramme annoté et constats.*

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
