*Version en ligne :*

Votre clé ne passe ni par ce site ni par son hébergeur : elle part de votre navigateur directement chez le fournisseur. La case **Se souvenir des clés API sur votre appareil**, dans Options, décide où elle est gardée :

*Version Docker :*

Le plus sûr est de régler les clés sur le serveur (voir le [README](https://github.com/Leylines-Prism/bpmn-pilot#readme)) : elles n'arrivent jamais à votre navigateur. La saisie dans Options est coupée par défaut (`BROWSER_KEYS`). Une fois ouverte, une clé saisie dans Options passe par votre serveur sans y être enregistrée. Dans votre navigateur, la case **Se souvenir des clés API sur votre appareil** décide où elle est gardée :

| Case | Où est la clé | Jusqu'à quand |
| --- | --- | --- |
| Décochée (par défaut) | Stockage de session de l'onglet | Elle s'efface à la fermeture de l'onglet |
| Cochée | Stockage local du navigateur | Elle reste jusqu'au clic sur **Effacer les clés API** |

La clé est gardée sans chiffrement. La page n'exécute aucun script venu d'ailleurs. Une extension de navigateur malveillante, ou quelqu'un sur votre session, peut en revanche lire une clé gardée dans votre navigateur.

Chaque clé est liée à l'adresse pour laquelle vous l'avez saisie. Si l'adresse du fournisseur change ensuite, l'éditeur demande confirmation avant d'y envoyer la clé, au **Tester** ou à l'**Enregistrer**, et le co-pilote refuse d'envoyer un message tant qu'elle n'est pas donnée. Dans **Options**, l'encadré **Destination des requêtes** dit où partent vos messages, le diagramme et les fichiers joints : fournisseur, adresse, transport (HTTPS ou non), trajet et état de la clé.

> [!WARNING]
> Sur un ordinateur partagé, laissez la case décochée et fermez l'onglet en partant.

> [!NOTE]
> **Usage responsable**
>
> Créez une clé réservée à cet éditeur, à durée courte et avec un plafond de dépense. En cas de fuite, elle ne sert qu'ici et se révoque sans toucher au reste.

---

<sub>Page générée depuis l'aide de l'éditeur (v1.5.0). Toute modification faite ici est remplacée à la release suivante : modifiez `aide.html` dans le dépôt.</sub>
