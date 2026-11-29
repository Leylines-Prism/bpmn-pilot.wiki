**Camunda 8** et **Camunda 7**, sous **BPMN pour Camunda** dans Exporter, produisent un fichier qui s'ouvre dans Camunda Modeler sur la bonne plateforme :

- chaque processus est marqué exécutable ;
- les conditions sont traduites en FEEL (`=montant < 3000`) ou en JUEL (`${montant < 3000}`), depuis le champ Condition ou le libellé du flux ;
- une activité qui a un Assigné à devient une tâche utilisateur assignée ;
- une règle que le moteur ne peut pas lire reste dans le libellé et figure dans la liste des conditions à écrire.

Le diagramme ouvert ne change pas. Formulaires, connecteurs et variables restent à définir dans Camunda.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.4.7). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
