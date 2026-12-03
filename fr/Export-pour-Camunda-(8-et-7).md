**Camunda 8** et **Camunda 7**, sous **BPMN pour Camunda** dans Exporter, produisent un fichier qui s'ouvre dans Camunda Modeler sur la bonne plateforme :

- chaque processus est marqué exécutable ;
- les conditions sont traduites en FEEL (`=montant < 3000`) ou en JUEL (`${montant < 3000}`), depuis le champ Condition ou le libellé du flux ;
- une activité qui a un Assigné à devient une tâche utilisateur assignée ;
- une règle que le moteur ne peut pas lire reste dans le libellé et figure dans la liste des conditions à écrire ;
- une tâche de règle métier liée à une table appelle sa décision (`zeebe:calledDecision` pour Camunda 8, `camunda:decisionRef` pour Camunda 7). Le fichier `.dmn` se déploie avec lui.

Le diagramme ouvert ne change pas. Formulaires, connecteurs et variables restent à définir dans Camunda.

<a id="validation-camunda"></a>
## Validation Camunda

À chaque export, le fichier produit passe par les règles que Camunda publie lui-même (`bpmnlint-plugin-camunda-compat`, celles de Camunda Modeler), pour Camunda 8.10 ou 7.24. La barre d'état dit « validé pour Camunda 8.10 », ou ce qui reste. S'il y a quelque chose à voir, une fenêtre range les remarques en trois groupes :

- **Non pris en charge** : un élément ou un réglage que cette version refuse. C'est le diagramme qui doit changer, sinon le déploiement échoue.
- **À compléter dans Camunda Modeler** : un réglage du moteur qu'un modèle de documentation ne porte pas, comme le type de travail d'une tâche de service ou le message d'un événement. Normal avant un déploiement.
- **Avertissements** : ils n'empêchent pas le déploiement.

Les messages sont ceux de Camunda, en anglais. Pour Camunda 7, le jeu de règles publié ne vérifie que la durée de conservation de l'historique, que l'export écrit toujours. Un agent MCP obtient la même validation avec `validate_diagram` et `target`, ou dans le résultat de `export_diagram`.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.2). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
