# Configuration

Corvus se configure par **variables d'environnement**. Sur une installation Linux, elles se mettent dans `/etc/corvus/corvus.env`,
puis `sudo corvus restart`. Avec Docker, utilisez `-e` ou `docker-compose.yml`.

| Variable | Défaut | Rôle |
|---|---|---|
| `PORT` | `7680` | Port HTTP |
| `BIND` | `127.0.0.1` | Adresse d'écoute (IP publique refusée) |
| `CORVUS_DATA` | `./data` | Petit dossier de configuration (token d'amorçage) ; contient aussi la base si `CORVUS_STORAGE` est vide |
| `CORVUS_STORAGE` | — | **Données lourdes** : base SQLite, enregistrements de session, sauvegardes. Ex. `/mnt/ssd/corvus`. Le dossier doit exister : Corvus refuse de démarrer si le disque n'est pas monté |
| `HOST_PROBE_SEC` | `60` | Intervalle de la sonde d'état des hôtes (0 = désactivée) ; les hôtes injoignables sont re-testés de plus en plus rarement (jusqu'à 15 min) |
| `HOST_DOWN_ALERT_MIN` | `5` | Alerte (journal + push) quand un hôte reste injoignable plus longtemps |
| `METRICS_INTERVAL_SEC` | `30` | Collecte de fond des métriques (0 = désactivée) ; un hôte injoignable est sauté |
| `RECORD_SESSIONS` | `1` | Enregistre les sessions de terminal (sortie seulement) |
| `RECORDING_MAX_MB` | `50` | Taille max d'un enregistrement (au-delà, il s'arrête proprement) |
| `CORVUS_MIN_FREE_MB` | `2048` | Seuil d'alerte d'espace libre (le plus grand de ce seuil et de 5 % du disque) |
| `RETENTION_METRICS_RAW_DAYS` | `7` | Conservation des métriques détaillées (ensuite : agrégats horaires) |
| `RETENTION_METRICS_HOURLY_DAYS` | `365` | Conservation des agrégats horaires |
| `RETENTION_RECORDINGS_DAYS` | `90` | Conservation des enregistrements de session |
| `RETENTION_UNDO_DAYS` | `30` | Conservation des sauvegardes « annulables » |
| `RETENTION_REWIND_DAYS` | `90` | Conservation de l'historique de l'agent (Rembobiner) |
| `BEHAVIOR_LEARN_DAYS` | `14` | Durée d'apprentissage de l'empreinte du normal |
| `CORVUS_MASTER_PASSPHRASE` | — | Passphrase de chiffrement des secrets (**recommandée** : sinon la clé est dérivée du token, stocké dans le même dossier). Migration automatique |
| `CORVUS_ALLOWED_ORIGINS` | — | Origines supplémentaires autorisées (séparées par des virgules) |
| `TRUST_PROXY` | `loopback` | Confiance dans `X-Forwarded-*` (valeur Express `trust proxy`) |
| `SESSION_TTL_DAYS` | `30` | Durée des sessions navigateur |
| `TERM_GRACE_SEC` | `300` | Survie d'un terminal sans navigateur attaché |
| `TERM_BUFFER_KB` | `256` | Tampon de reprise par terminal |
| `SSH_READY_TIMEOUT_MS` | `15000` | Délai de connexion SSH |
| `SSH_IDLE_MIN` | `10` | Fermeture des connexions SSH inactives |
| `MAX_UPLOAD_MB` | `1024` | Taille max d'un envoi de fichier |
| `MAX_PREVIEW_MB` | `20` | Taille max d'un aperçu d'image |
| `CORVUS_WEB_PROXY` | `1` | Active le proxy web |
| `CORVUS_PROXY_ALLOW_PRIVATE` | `0` | Autorise le proxy vers les réseaux privés (LAN) |
| `CORVUS_VAPID_SUBJECT` | `mailto:corvus@example.com` | Contact VAPID des notifications push (Apple refuse en 403 un contact en `localhost` ; mettez le vôtre si vous voulez) |
| `COPY_MAX_MB` | `2048` | Taille totale maximale d'une [copie d'hôte à hôte](Copie-d-hote-a-hote) |
| `COPY_MAX_FILES` | `5000` | Nombre maximal de fichiers dans un dossier copié |
| `COPY_MAX_MBPS` | `0` | Débit maximal d'une copie en Mo/s (0 = illimité) |
| `TAILSCALE_BIN` | `tailscale` | Chemin du CLI Tailscale |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |

## Automatisation (playbooks, 1.3)

Aucune **nouvelle variable d'environnement** : l'interrupteur général (`automation.enabled`, faux par défaut), les secrets nommés, les planifications, les déclencheurs et les webhooks se règlent dans l'écran **Playbooks**
(administrateur) et sont stockés en base (secrets chiffrés dans le coffre). Une variable existante les concerne :

| Variable | Effet |
|---|---|
| `CORVUS_RATE_BACKUP_PER_MIN` (10) | plafond **strict** par compte et par IP, **partagé** entre les sauvegardes, le **lancement d'un playbook** et l'**arrêt d'urgence** |

Le webhook entrant (`POST /api/hooks/run`) a ses propres limites (30 par minute et par IP, 6 par minute et par jeton), non réglables.

## Posture et mises à jour (1.4)

Aucun réglage de `config.json` : tout se règle dans l'interface. L'**administrateur** choisit le profil de chaque hôte et ses exceptions justifiées (écran *Conformité*) et, facultativement, une **fenêtre de maintenance** pour les mises à jour (`GET/PUT /api/updates/window`, heure UTC). Les **corrections guidées** exigent l'**interrupteur général des playbooks** (voir ci-dessus). L'audit et l'application de mises à jour utilisent le plafond **strict** du limiteur de débit.

## Commandes

| Commande | Rôle |
|---|---|
| `npm run token` | Afficher le token d'accès |
| `npm run token:rotate` | Nouveau token, re-chiffrement des secrets, révocation des sessions |
| `sudo corvus token` / `rotate-token` / `status` / `logs N` / `restart` | Équivalents sur une installation Linux |

## Exemples

Placer les données sur un SSD :

```bash
echo 'CORVUS_STORAGE=/mnt/ssd/corvus' | sudo tee -a /etc/corvus/corvus.env
```

Protéger les secrets avec une passphrase :

```bash
echo 'CORVUS_MASTER_PASSPHRASE=une phrase longue et unique' | sudo tee -a /etc/corvus/corvus.env
sudo corvus restart
```

La migration est automatique. **Si vous perdez la passphrase, les secrets sont perdus.** Elle reste nécessaire après une restauration.

Donner à un opérateur des alertes plus tardives sur les hôtes injoignables : `HOST_DOWN_ALERT_MIN=15`.

Autoriser le proxy vers un service du LAN : `CORVUS_PROXY_ALLOW_PRIVATE=1` (voir [Sécurité](Securite)).
