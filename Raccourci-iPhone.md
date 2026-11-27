# Raccourci iPhone : envoyer un fichier vers Corvus

Safari **ne gère pas** `share_target` : une application web installée sur iPhone ne peut pas apparaître dans le menu Partager. Il ne faut pas
faire semblant : la solution est un **Raccourci Apple** qui appelle l'API de Corvus avec un **jeton d'API personnel** (`cvu_…`).

> ⚠️ **Non testé sur un vrai iPhone** : cette page décrit l'appel d'API (vérifié par les tests de Corvus) et la façon standard de le
> faire avec l'application Raccourcis. Les noms exacts des actions peuvent varier selon la version d'iOS.

## 1. Préparer

- L'iPhone doit être connecté à **Tailscale** (le VPN actif).
- Créez un compte **opérateur** dédié (ou utilisez le vôtre) dont l'accès se limite à l'hôte de destination.
- Dans Corvus : **Réglages → Mon compte → Jetons d'API** → créez un jeton « iPhone » et **copiez-le** (il ne sera plus affiché).
  Un jeton ne peut **ni créer d'autres jetons, ni enregistrer de passkey, ni créer de compte** : s'il est volé, révoquez-le.
- Notez l'**identifiant de l'hôte** de destination :

```bash
curl -s -H "Authorization: Bearer cvu_VOTRE_JETON" https://<machine>.<tailnet>.ts.net/api/hosts | python3 -m json.tool | grep -E '"(name|id)"'
```

## 2. Créer le Raccourci

Application **Raccourcis** → **+** → nommez-le « Envoyer vers Corvus », puis :

1. Touchez **ⓘ** (détails) → activez **Afficher dans la feuille de partage** → types acceptés : **Images, Médias, Fichiers** (et au besoin PDF).
2. Action **Encoder l'URL** (ou « URL Encode ») sur la variable **Nom** de l'*Entrée du raccourci* → résultat « Nom encodé ».
3. Action **Obtenir le contenu de l'URL** :
   - **URL** : `https://<machine>.<tailnet>.ts.net/api/hosts/<ID_HÔTE>/fs/upload?dir=~/Uploads&name=` suivi de la variable **Nom encodé** ;
   - **Méthode** : `POST` ;
   - **En-têtes** : `Authorization` = `Bearer cvu_VOTRE_JETON` et `Content-Type` = `application/octet-stream` ;
   - **Corps de la requête** : **Fichier** → *Entrée du raccourci*.
4. Action **Afficher la notification** avec le résultat (réponse `201` et `{"path":…,"size":…}` si tout va bien).

Ensuite, depuis une photo ou un fichier : **Partager → Envoyer vers Corvus**.

## Bon à savoir

| Sujet | Détail |
|---|---|
| **Dossier** | `dir=~/Uploads` doit **exister** sur l'hôte (créez-le une fois). `~` désigne le dossier personnel. |
| **Écrasement** | **Jamais** : un fichier du même nom donne l'erreur `409`. Ajoutez la date au nom (variable *Date actuelle*) pour des noms uniques (les photos de l'iPhone s'appellent souvent `IMG_0001.jpg`, qui se répètent). |
| **Taille** | limitée par `MAX_UPLOAD_MB` (1024 Mo par défaut) ; `413` au-delà. |
| **Droits** | opérateur sur l'hôte. `403` si lecture seule ; **`404`** si l'hôte n'est pas accordé à ce compte. |
| **Journal** | chaque envoi est journalisé (compte, hôte, chemin, taille). |
| **Jeton perdu ou iPhone volé** | **Réglages → Mon compte → Jetons d'API → Révoquer**. Le jeton est stocké en clair dans le Raccourci : n'en faites pas un jeton d'administrateur. |
| **Pas de VPN** | l'appel échoue (« connexion impossible ») : activez Tailscale. |

## Équivalent en ligne de commande

```bash
curl -fsS -X POST \
  -H "Authorization: Bearer $CORVUS_API_TOKEN" -H "Content-Type: application/octet-stream" \
  --data-binary @photo.jpg \
  "https://<machine>.<tailnet>.ts.net/api/hosts/<ID_HÔTE>/fs/upload?dir=~/Uploads&name=photo.jpg"
```

Voir aussi [Partager vers Corvus](Partager-vers-Corvus) (Android et ordinateur) et l'[API](API).
