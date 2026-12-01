# API

Tout ce que fait l'interface passe par une API REST JSON (`/api/…`) que vous pouvez appeler depuis un script. Les routes sont les mêmes
pour tous : **c'est le rôle du compte et ses droits par hôte qui décident**, pas la façon d'appeler.

## Authentification

| Méthode | Usage | Particularités |
|---|---|---|
| **Jeton d'API** `Authorization: Bearer cvu_…` | scripts, Raccourci iPhone, intégrations | pas de TOTP ; **pas d'en-tête CSRF** ; **API seulement** (il n'ouvre pas l'interface) |
| **Session** (cookie `corvus_sid`) | l'interface web | après mot de passe + TOTP (ou passkey) ; toute requête qui modifie exige `X-Corvus: 1` et une origine identique |

Créez un jeton dans **Réglages → Mon compte → Jetons d'API** (affiché une seule fois). **Révoquez-le** quand il a servi. Depuis la 1.1,
un jeton **ne peut ni créer de jeton, ni enregistrer ou retirer de passkey, ni changer de mot de passe, ni gérer les comptes
(`/users`) ou restaurer une sauvegarde** : ces routes répondent `403 SESSION_REQUIRED` — il faut une session de navigateur.

```bash
export CORVUS=https://<machine>.<tailnet>.ts.net
export CORVUS_API_TOKEN=cvu_…        # jamais dans un fichier versionné
curl -s -H "Authorization: Bearer $CORVUS_API_TOKEN" $CORVUS/api/hosts
```

## Format des réponses et erreurs

Succès : JSON. Erreur : `{ "error": { "code": "…", "message": "…" } }`.

| Statut | Signification |
|---|---|
| 400 | entrée invalide (chemin, nom, taille, confirmation manquante `CONFIRM_REQUIRED`…) |
| 401 | non authentifié, jeton invalide ou révoqué |
| 403 | rôle insuffisant, CSRF, `SESSION_REQUIRED` |
| **404** | **hôte non accordé ou inexistant** (même réponse : l'existence d'un hôte n'est jamais révélée), ressource introuvable |
| 409 | existe déjà (jamais d'écrasement silencieux) |
| 413 | trop volumineux ; 415 : binaire / encodage |
| 429 | trop de tentatives ou de copies simultanées |
| 502 | l'hôte est injoignable (SSH / SFTP) |

## Rôles

**Lecteur** lit · **opérateur** agit · **administrateur** administre. Un droit par hôte ne dépasse jamais le rôle du compte.
« Niveau hôte » ci-dessous = le droit minimal **sur l'hôte visé**.

## Routes principales

### Hôtes et fichiers
| Route | Niveau |
|---|---|
| `GET /api/hosts` · `GET /api/hosts/:id` | lecteur |
| `POST /api/hosts` · `PATCH`/`DELETE /api/hosts/:id` | administrateur |
| `GET /api/hosts/:id/fs/list?path=` · `fs/read?path=` · `fs/download?path=` · `fs/preview?path=` | lecteur |
| `PUT fs/write` · `POST fs/upload?dir=&name=&overwrite=` · `fs/mkdir` · `fs/rename` · `fs/delete` | opérateur |

### Comparer
`POST /api/compare` — lecteur **sur chaque hôte** (404 sinon).
```bash
curl -s -X POST -H "Authorization: Bearer $CORVUS_API_TOKEN" -H "Content-Type: application/json" $CORVUS/api/compare \
  -d '{"path":"/etc/ssh/sshd_config","hostIds":["<id1>","<id2>"],"reveal":false}'
```
Réponse : `hosts[]` (état de lecture par hôte), `diffs[]` (lignes `{k, a, b}` avec `k` = `=`, `~` modifiée, `-`, `+`, `…` replié), `masked`.
`reveal: true` démasque les valeurs sensibles (journalisé). 2 à 5 hôtes, 512 Ko par fichier. → [Comparer](Comparer)

### Copie d'hôte à hôte
Opérateur ; **lecteur** sur la source, **opérateur** sur la destination.
```bash
# démarrer (202) — overwrite exige confirm:true ; un dossier existant n'est jamais écrasé
curl -s -X POST -H "Authorization: Bearer $CORVUS_API_TOKEN" -H "Content-Type: application/json" $CORVUS/api/fs/copy \
  -d '{"from":{"hostId":"<A>","path":"~/photos"},"to":{"hostId":"<B>","dir":"~/sauvegardes","name":"photos"}}'
curl -s -H "Authorization: Bearer $CORVUS_API_TOKEN" $CORVUS/api/fs/copy/<id>        # progression : state, bytes, totalBytes, files
curl -s -X DELETE -H "Authorization: Bearer $CORVUS_API_TOKEN" $CORVUS/api/fs/copy/<id>   # annuler (aucun résidu)
```
États : `running`, `done`, `failed`, `cancelled`. → [Copie d'hôte à hôte](Copie-d-hote-a-hote)

### Envoi d'un fichier (utilisé par le Raccourci iPhone)
`POST /api/hosts/:id/fs/upload?dir=~/Uploads&name=photo.jpg`, corps brut `application/octet-stream` — opérateur sur l'hôte, `409` si le fichier existe,
`413` au-delà de `MAX_UPLOAD_MB`. → [Raccourci iPhone](Raccourci-iPhone)

### Enregistrements de session
| Route | Rôle |
|---|---|
| `GET /api/recordings` | vos sessions (l'administrateur voit toutes) |
| `GET /api/recordings/search?q=&before=&hostId=` | recherche dans **toutes** vos sessions visibles (curseur `next` si le budget de temps est atteint) |
| `GET /api/recordings/:id` | relecture (asciicast v2) |
| `GET /api/recordings/:id/search?q=&offset=&limit=` | occurrences `{t, snippet}` : `t` = instant en secondes |
| `GET /api/recordings/:id/export` | téléchargement `.cast` |

`q` : 1 à 200 caractères, **texte cherché tel quel** (pas d'expression régulière), insensible à la casse. La requête n'est **jamais** écrite dans le journal.
Un enregistrement qui n'est pas à vous (ou d'un hôte devenu inaccessible) répond `404`, comme un enregistrement inexistant.

### Alertes, notifications, isolement
| Route | Niveau |
|---|---|
| `GET /api/alerts?open=1` | lecteur (ses hôtes) |
| `POST /api/alerts/:id/ack` | opérateur |
| `POST /api/alerts/ack-all` `{"confirm":true}` | opérateur — acquitte les alertes ouvertes **que vous voyez** (5 000 au plus) ; rien n'est supprimé (1.4.2) |
| `GET /api/push/latest?endpoint=…` | prochaine notification de **cet appareil** (son abonnement push) + `actions[]` calculées pour **votre** compte (`open`, `ack`, `isolate`) ; droits revérifiés à la livraison (1.4.2) |
| `GET /api/notifications/prefs` | lecteur — vos préférences de notification (catalogue avec l'état effectif) (1.4.2) |
| `PUT /api/notifications/prefs` `{"prefs":{"git":true,"admin.host-update":false,"self":true}}` | lecteur — **vos** préférences seulement ; clés du catalogue, valeur `true`, `false` ou `null` (défaut) (1.4.2) |
| `DELETE /api/notifications/prefs` `{"confirm":true}` | lecteur — retour aux réglages par défaut (1.4.2) |
| `PATCH /api/hosts/:id` `{"alertsMuted":true}` | **administrateur de l'hôte** — couper les alertes non critiques de l'hôte (1.4.2) |
| `GET /api/hosts/:id/isolation` | lecteur |
| `POST /api/hosts/:id/isolation` `{"action":"isolate","ttlSec":900,"confirm":true}` ou `{"action":"release","confirm":true}` | **administrateur de l'hôte** |

### Administration d'un hôte
| Route | Niveau |
|---|---|
| `GET admin/services` · `admin/updates` | lecteur |
| `GET admin/logs` · `admin/firewall` · `admin/users` | **opérateur** (depuis la 1.1) |
| `POST admin/…` (services, ufw, comptes, mises à jour) | administrateur, avec `confirm: true` |
| `GET rewind/events` · `rewind/changes` | lecteur |
| `GET rewind/diff` · `rewind/version/:sha` | **opérateur** (depuis la 1.1) |
| `POST rewind/restore` | administrateur, avec `confirm: true` |
| `GET xray/live` | lecteur |
| `POST xray/proc` (geler, dégeler, arrêter) | **administrateur de l'hôte** (depuis la 1.1) |

### Posture et mises à jour (1.4)
`GET /api/posture/checks` · `GET /api/posture/fleet` · `GET /api/posture/report?format=html|json` · `POST /api/posture/fleet/audit {hostIds|group}` (opérateur sur **tous**) ·
`PUT /api/posture/exceptions {checkId, justification}` · `DELETE /api/posture/exceptions/:checkId` (administrateur) ·
`GET /api/hosts/:id/posture` · `…/posture/history` · `…/posture/diff?audit=` · `…/posture/audits/:auditId` · `…/posture/report?format=` (lecteur) ·
`POST /api/hosts/:id/posture/audit` (opérateur) · `PUT /api/hosts/:id/posture/profile {profile}` · `PUT …/posture/exceptions` · `DELETE …/posture/exceptions/:checkId` (administrateur de l'hôte) ·
`GET|POST /api/hosts/:id/posture/fix/:checkId` (plan ; lancement avec `{confirm: true, hostName}`) · `GET …/posture/fixes/:fixId` ·
`GET /api/updates/fleet` · `GET|PUT /api/updates/window` (PUT : administrateur) · `GET /api/hosts/:id/updates` · `POST …/updates/scan` · `POST …/updates/apply {confirm: true, securityOnly?}` (opérateur) ·
`POST /api/updates/apply {hostIds|group, confirm: true}` · `GET /api/updates/runs/:runId?since=` · `POST /api/updates/runs/:runId/cancel`.
Voir [Audit de posture](Audit-de-posture) et [Mises à jour des hôtes](Mises-a-jour-des-hotes).

### Divers
`GET /api/journal?type=&hostId=&limit=&before=` (vos actions et vos hôtes ; l'administrateur voit tout) ·
`GET /api/journal/verify` (administrateur) · `GET /api/system/status` · `GET /api/health` (public) ·
`GET /api/agent/install.sh` (public, sans secret).

## Limites et bonnes pratiques

- Les identifiants d'hôte sont des chaînes `[a-z0-9]{8,32}` ; les chemins n'acceptent ni nul ni saut de ligne (4096 caractères au plus).
- Les échecs d'authentification sont limités par IP (puis `429`). N'envoyez jamais un jeton dans une URL.
- Toute action **destructive** exige `confirm: true`.
- Chaque appel qui agit est **journalisé** avec le compte, l'adresse IP et l'hôte (voir [Sécurité](Securite)).
