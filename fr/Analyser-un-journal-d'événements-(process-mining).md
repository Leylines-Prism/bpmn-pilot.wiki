Vos logiciels (ERP, CRM, outil de tickets) notent ce qui s'est réellement passé : pour chaque dossier (une instance du processus), quelle étape et quand. **Analyser un journal d'événements (process mining)** confronte ce journal au diagramme.

1. Choisissez un CSV (une ligne par étape réalisée) ou un fichier XES, compressé ou non. **Essayer avec l'exemple** charge 412 commandes fictives.
2. Vérifiez les colonnes devinées : dossier, étape et date sont obligatoires, fin et ressource facultatives.
3. Vérifiez l'association de chaque étape du journal à un élément du diagramme.
4. **Analyser**.

Le panneau qui s'ouvre a trois onglets :

- **Passages** : la carte de chaleur avec les chiffres réels. **Appliquer les pourcentages du journal aux passerelles** écrit les parts observées dans les [probabilités](Simulation-et-carte-de-chaleur#probabilites).
- **Durées** : l'attente médiane avant chaque étape. Les trois plus longues sont marquées comme goulets.
- **Écarts** : la part des dossiers conformes, la fitness (de 0 à 1), et les écarts du plus fréquent au plus rare. Un clic sélectionne l'élément.

![Le diagramme de commande avec le panneau Process mining sur l'onglet Écarts : 84 % des dossiers suivent le schéma, quatre écarts listés, et des pastilles rouges sur Vérifier le paiement, Vérifier le stock et Facturer.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-journal-ecarts.webp)

*L'exemple fourni : 345 commandes sur 412 suivent le schéma, et la facture part 26 fois avant l'expédition.*

Sans diagramme, **Dessiner le processus à partir du journal…** en tire une première version, sans IA et avec des passerelles exclusives seulement. **Demander au Co-pilote IA** lui envoie les totaux pour un modèle plus fin.

![La fenêtre d'analyse : 412 dossiers, 2 468 événements, et pour chaque étape du journal son nombre de lignes et l'élément du diagramme associé.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-journal-etapes.webp)

*Chaque étape du journal trouve son élément du diagramme.*

![Le schéma tiré du journal, avec les glissières Étapes affichées et Chemins affichés, et les boutons Demander au Co-pilote IA et Remplacer le diagramme.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.3/src/help/img/fr-journal-decouverte.webp)

*Le processus tiré du journal, chemins rares masqués.*

Le journal reste dans votre navigateur. Seuls des totaux en sortent, et seulement si vous cochez **Garder les totaux dans le fichier .bpmn**. Attention : un CSV joint dans la discussion du co-pilote part en entier chez le fournisseur d'IA.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.3). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
