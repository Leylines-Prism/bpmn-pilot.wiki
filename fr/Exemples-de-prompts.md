Des prompts à adapter, pour tous les fournisseurs. Le co-pilote répond dans la langue du prompt.

![Diagramme dessiné par le co-pilote depuis le prompt : un pool Entreprise avec les couloirs Salarié, Manager, Achats et Comptabilité, une décision Demande acceptée ?, et des flux de messages vers un pool Fournisseur.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/docs/prompt-example.fr.png)

*« Dessine une demande d'achat : le salarié saisit sa demande, son manager l'accepte ou la refuse. Si elle est acceptée, les achats commandent au fournisseur, puis la comptabilité paie la facture. En cas de refus, le salarié est prévenu. » Un seul message, un seul passage.*

<details>
<summary>20 prompts de démonstration, prêts à copier-coller</summary>

## Modéliser

**À partir d'une description**

```text
Dessine notre processus de retour client. Le client dépose une demande de retour. Le service client vérifie que l'achat date de moins de 30 jours : sinon, la demande est refusée et le client est prévenu du motif. Sinon, l'entrepôt réceptionne le colis et contrôle l'article. La comptabilité rembourse ensuite le client, en totalité, ou à moitié prix si l'article est abîmé. Un couloir par service.
```

**À partir d'un document joint**

```text
Modélise le processus décrit dans la procédure jointe, avec un couloir par rôle. Reprends les mots du document pour nommer les tâches. Liste ensuite ce que le document laisse flou, au lieu de deviner.
```

Pièce jointe : Word, Excel, PowerPoint, PDF ou photo de tableau blanc (voir [Partir d'un fichier](Co-pilote-IA)).

**À partir d'e-mails**

```text
Voici les e-mails échangés pour référencer notre dernier fournisseur. Dessine le processus que nous avons réellement suivi, du premier contact à la première commande. Ajoute une annotation sur chaque étape dont personne n'est clairement responsable.
```

E-mails collés à la suite du prompt, ou joints en .eml ou .txt.

**Collaboration entre organisations**

```text
Modélise les échanges entre le client, notre entreprise et le transporteur, avec un pool chacun. Le client passe commande. Nous la confirmons et réservons le transporteur. Le transporteur enlève le colis, le livre et nous envoie la preuve de livraison. Nous facturons alors le client.
```

**Une étape confiée à un agent IA**

```text
Ajoute après « Demande reçue » une étape d'agent IA « Qualifier la demande ». L'agent peut lire les pièces jointes, consulter le fichier client et calculer le score. Un conseiller revoit sa proposition avant la décision. Si l'agent ne répond pas en 10 minutes, la demande est traitée à la main.
```

Voir [Modéliser un agent IA](Modéliser-un-agent-IA-(sous-processus-ad-hoc)).

## Modifications en masse

**Mise en forme par type ou par sens**

```text
Mets toutes les tâches manuelles en orange, avec le texte en gras. Mets en rouge les événements de fin qui signifient un échec.
```

**Typage et nommage**

```text
Transforme chaque tâche faite par une personne en tâche utilisateur, et chaque tâche faite par un logiciel en tâche de service. Renomme ensuite les tâches qui ne suivent pas la forme « verbe + objet ».
```

**Délai sur une tâche**

```text
Ajoute une minuterie non interruptive de 3 jours sur la tâche de validation. Quand elle se déclenche, envoie une relance au manager.
```

**Traduction**

```text
Traduis toutes les étiquettes du diagramme en anglais, en gardant le sens et les conventions de nommage.
```

## Contrôler, ranger, exporter

**Revue de conformité BPMN**

```text
Relis ce diagramme selon les bonnes pratiques BPMN. Liste les problèmes, du plus important au moins important, avec une correction concrète pour chacun. Ne modifie rien pour l'instant.
```

**Correction et mise en page**

```text
Corrige les erreurs de validation, puis range proprement le diagramme. N'ajoute et ne retire aucune étape : si une correction change ce que fait le processus, demande-moi d'abord.
```

**Synthèse du processus**

```text
Résume ce processus en dix lignes au plus, pour un nouveau collaborateur : acteurs, enchaînement des étapes et décisions.
```

**Export PDF**

```text
Exporte le diagramme en PDF, sous le nom « Retours clients ».
```

Le fichier n'est téléchargé qu'au clic sur **Télécharger**, sous la réponse.

**Analyse du processus**

```text
Lis le rapport de processus, avec une simulation de 100 instances. Propose trois améliorations du processus lui-même, avec pour chacune la modification du diagramme et l'effet attendu. Ne modifie rien.
```

**Documentation des activités**

```text
Remplis le champ Documentation de chaque activité qui n'en a pas, en une phrase : qui fait quoi, avec quel résultat.
```

**Probabilités des branches**

```text
Renseigne une probabilité sur chaque flux sortant des passerelles exclusives, d'après les libellés et le contexte. Liste tes hypothèses.
```

Elles servent au bouton **Lancer** de la carte de chaleur.

**Formulaires des tâches**

```text
Rédige le formulaire de chaque tâche utilisateur : un champ par donnée que la personne saisit, avec le bon type et les valeurs prévues. Reprends comme clés les variables que lisent les passerelles et les tables de décision qui suivent, puis dis-moi ce que le contrôle des données signale encore.
```

Demande le module [Formulaires des tâches](Formulaires-des-tâches).

## Prompts structurés

Pour un résultat plus fin dès le premier essai : un rôle, un contexte, des règles de modélisation et un livrable attendu. Le bouton **Copier** garde les retours à la ligne.

**Cadrage complet d'un processus**

```text
Rôle : tu es analyste processus senior, rigoureux sur la norme BPMN 2.0.
Contexte : une PME de 80 personnes. L'intégration d'un nouveau salarié mobilise les RH, le manager, le service informatique et les services généraux.
Objectif : modéliser le processus, de l'acceptation de l'offre à la fin de la période d'essai.
Règles de modélisation :
- un couloir par acteur, nommé par son rôle
- des tâches au format « verbe + objet », typées : utilisateur, service ou manuelle
- une passerelle parallèle pour ce qui se prépare en même temps : poste, accès, badge
- une échéance à 5 jours ouvrés avant l'arrivée, avec relance du service concerné si le matériel n'est pas prêt
- deux fins distinctes : période d'essai validée, période d'essai rompue
Livrable : le diagramme rangé, puis la liste des hypothèses que tu as faites.
```

**Diagnostic puis version cible**

```text
Rôle : consultant en amélioration continue.
Étape 1, diagnostic : analyse le diagramme ouvert sans le modifier. Relève les attentes, les doubles saisies, les allers-retours entre couloirs, les décisions sans responsable et les chemins qui n'aboutissent pas.
Étape 2, proposition : présente au plus cinq améliorations, classées par gain attendu, avec pour chacune le problème, la modification du diagramme et le risque.
Étape 3, après mon accord seulement : applique les améliorations retenues. Garde le nom des étapes inchangées, colore en vert les éléments nouveaux et en orange les éléments modifiés, puis range le diagramme.
Contrainte : aucune étape réglementaire ne disparaît. En cas de doute, demande-moi.
```

**Plusieurs organisations, avec exceptions et délais**

```text
Contexte : déclaration d'un sinistre automobile entre l'assuré, l'assureur et le garage agréé. Un pool par organisation, échanges par flux de messages.
Chemin nominal : l'assuré déclare le sinistre en ligne. L'assureur vérifie la couverture, missionne un expert, puis valide le devis du garage. Le garage répare le véhicule et facture l'assureur, qui règle la facture.
Exceptions à modéliser :
- contrat non couvert : refus motivé envoyé à l'assuré, dossier clos
- pièces justificatives manquantes : relance à 7 jours (minuterie non interruptive), clôture du dossier à 30 jours (minuterie interruptive)
- devis supérieur à 5 000 € : validation par un responsable
Exigences : événements nommés au participe passé (« Sinistre déclaré »), probabilité indicative sur chaque branche, champ Documentation rempli pour chaque tâche de l'assureur.
Pour finir : vérifie le diagramme, corrige ce qui échoue et résume le processus en cinq lignes.
```

</details>

![La version 2 : pool Client relié par des flux de messages, couloir Automatisation (agent IA) et sous-processus Gérer le change.](https://raw.githubusercontent.com/Leylines-Prism/bpmn-pilot/v1.5.2/src/help/img/fr-exemple-v2.webp)

*La version 2, deux pools et un sous-processus.*

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.2). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
