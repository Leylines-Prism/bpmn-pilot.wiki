## Vérification BPMN (bpmnlint)

[bpmnlint](https://github.com/bpmn-io/bpmnlint) relit le diagramme pendant que vous dessinez : pastille rouge pour une erreur, orange pour un avertissement. Au survol, le message et la règle, avec un lien vers son explication. Le compteur, en bas du canevas, totalise tout le diagramme, sous-processus repliés compris, et nomme le niveau des constats situés ailleurs (niveau « Mise en service »). Un clic mène au constat suivant, erreurs d'abord, sur le bon niveau. L'œil masque ou affiche les pastilles.

![Le sous-processus Gérer le change ouvert, sans pastille, et le compteur en bas : 1 erreur, niveau « Mise en service SD-WAN », avec le bouton œil à côté.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/fr-compteur-niveau.webp)

*Le compteur dit où est l'erreur.*

![Le niveau Mise en service SD-WAN ouvert, la tâche sans nom sélectionnée avec sa pastille rouge et son message : Il manque un libellé à cet élément.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/fr-compteur-clic.webp)

*Le clic ouvre le niveau et montre l'élément fautif.*

<details>
<summary>Les 28 règles vérifiées, avec leur explication</summary>

| Règle | Ce qu'elle vérifie | Nature | Niveau |
| --- | --- | --- | --- |
| [`start-event-required`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/start-event-required.md) | Chaque processus et sous-processus a un événement de début. | Bonne pratique | Erreur |
| [`end-event-required`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/end-event-required.md) | Chaque processus et sous-processus a un événement de fin. | Bonne pratique | Erreur |
| [`no-implicit-start`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-implicit-start.md) | Aucun élément ne démarre le processus à la place d'un événement de début (élément sans flux entrant). | Bonne pratique | Erreur |
| [`no-implicit-end`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-implicit-end.md) | Aucun élément ne termine le processus à la place d'un événement de fin (élément sans flux sortant). | Bonne pratique | Erreur |
| [`no-disconnected`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-disconnected.md) | Chaque élément est relié au reste du processus. | Bonne pratique | Erreur |
| [`label-required`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/label-required.md) | Les tâches, événements et passerelles portent un libellé. | Bonne pratique | Erreur |
| [`conditional-flows`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/conditional-flows.md) | Un flux qui part d'une séparation conditionnelle porte une condition, sauf le flux par défaut. | Norme | Erreur |
| [`no-implicit-split`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-implicit-split.md) | Une tâche ne se sépare pas en plusieurs flux sans condition : ajoutez une passerelle parallèle. | Bonne pratique | Erreur |
| [`fake-join`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/fake-join.md) | Une tâche ne reçoit pas plusieurs flux entrants : ajoutez une passerelle de jonction. | Bonne pratique | Avertissement |
| [`no-gateway-join-fork`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-gateway-join-fork.md) | Une passerelle ne fait pas à la fois jonction et séparation. | Bonne pratique | Erreur |
| [`superfluous-gateway`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/superfluous-gateway.md) | Une passerelle avec une seule entrée et une seule sortie est superflue. | Bonne pratique | Avertissement |
| [`superfluous-label`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/superfluous-label.md) | Un flux simple, sans condition ni passerelle de séparation, n'a pas besoin de libellé. | Bonne pratique | Avertissement |
| [`superfluous-termination`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/superfluous-termination.md) | Un événement de fin « Terminer » est inutile quand c'est la seule fin du processus. | Bonne pratique | Avertissement |
| [`no-multi-instance-termination`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-multi-instance-termination.md) | Dans un sous-processus multi-instance, « Terminer » n'arrête que l'instance en cours, pas les autres. | Bonne pratique | Avertissement |
| [`no-duplicate-sequence-flows`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-duplicate-sequence-flows.md) | Deux flux identiques ne relient pas les mêmes éléments. | Bonne pratique | Erreur |
| [`no-overlapping-elements`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-overlapping-elements.md) | Les formes ne se chevauchent pas et restent dans leur conteneur. | Bonne pratique | Avertissement |
| [`no-inclusive-gateway`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-inclusive-gateway.md) | La passerelle inclusive est déconseillée : elle est difficile à lire. | Bonne pratique | Avertissement |
| [`no-complex-gateway`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-complex-gateway.md) | La passerelle complexe est déconseillée : la norme l'admet, mais sa règle se lit mal. | Bonne pratique | Avertissement |
| [`event-based-gateway`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/event-based-gateway.md) | Une passerelle basée sur les événements a au moins deux sorties, sans condition. | Norme | Erreur |
| [`single-blank-start-event`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/single-blank-start-event.md) | Un processus a au plus un événement de début sans type. | Bonne pratique | Erreur |
| [`single-event-definition`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/single-event-definition.md) | Un événement n'a qu'un seul type (message, minuterie, signal…). | Bonne pratique | Erreur |
| [`sub-process-blank-start-event`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/sub-process-blank-start-event.md) | Un sous-processus commence par un événement de début sans type. | Norme | Erreur |
| [`event-sub-process-typed-start-event`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/event-sub-process-typed-start-event.md) | Un sous-processus événementiel commence par un événement de début typé. | Norme | Erreur |
| [`ad-hoc-sub-process`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/ad-hoc-sub-process.md) | Un sous-processus ad hoc ne contient ni événement de début ni événement de fin. | Norme | Erreur |
| [`link-event`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/link-event.md) | Les événements de lien vont par paires (envoi et réception) portant le même nom. | Norme | Erreur |
| [`global`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/global.md) | Les messages, signaux, erreurs et escalades ont un nom unique et sont utilisés au moins une fois. | Bonne pratique | Avertissement |
| [`no-bpmndi`](https://github.com/bpmn-io/bpmnlint/blob/main/docs/rules/no-bpmndi.md) | Chaque élément du processus a une forme sur le schéma. | Norme | Erreur |
| `bpmnpilot/event-triggers` | Chaque événement n'a qu'un déclencheur admis par la norme pour sa sorte : pas de fin minuteur, pas de début d'erreur hors d'un sous-processus événementiel, pas d'erreur non interruptive, annulation seulement dans une transaction. Voir la [matrice des événements](Mémo-des-symboles-BPMN#matrice-evenements). | Norme | Erreur |
| `bpmnpilot/gateway-branch-names` | Chaque branche qui sort d'une passerelle exclusive ou inclusive porte la réponse qu'elle représente (« Oui », « Non », « Montant > 3000 »). Dès qu'une branche a une condition, `conditional-flows` prend le relais. | Bonne pratique | Avertissement |
| `bpmnpilot/agent-review` | Le résultat d'une [étape d'agent IA](Modéliser-un-agent-IA-(sous-processus-ad-hoc)) passe par une personne (tâche utilisateur ou manuelle) sur chaque chemin, avant une fin. | Bonne pratique | Avertissement |
| `bpmnpilot/agent-escalation` | Une [étape d'agent IA](Modéliser-un-agent-IA-(sous-processus-ad-hoc)) a une sortie si l'agent échoue ou tarde : un événement en bordure (minuterie, erreur, escalade…). | Bonne pratique | Avertissement |

</details>

Pour apprendre la notation :

- [Référence BPMN de Camunda](https://camunda.com/bpmn/reference/) : chaque symbole et son usage (en anglais).
- [Camunda Academy](https://academy.camunda.com/page/bpmn) : cours en ligne de modélisation BPMN (en anglais).
- Chaîne YouTube [@mooccartopros4603](https://www.youtube.com/@mooccartopros4603) : cours en vidéo.
- [Affiche BPMN 2.0](https://bpm-conference.org/assets/docs/bpmn-poster/BPMN2_0_Poster_FR.pdf) (PDF) : tous les symboles sur une page.

## Ranger (mise en page automatique)

**Ranger**, en bas de la palette sous le bouton Palette, redispose tout le schéma de gauche à droite, après confirmation : utile après un import ou un dessin de l'IA. À chaque passerelle, la branche qui mène au plus grand nombre d'éléments reste sur la ligne, et les branches plus courtes (rejet, abandon) passent dessous. Les boucles de retour qui longent un autre flux ou traversent une forme sont retracées, et un libellé posé sur un flux est décalé. **Annuler** rend la disposition d'avant.

![La version à corriger, avec le compteur de la vérification qui signale les erreurs.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.0/src/help/img/fr-exemple-broken.webp)

*Les erreurs signalées par la vérification.*

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.0). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
