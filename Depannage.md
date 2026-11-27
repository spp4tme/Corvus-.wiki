# Dépannage

Commencez toujours par les journaux :

```bash
sudo corvus status
sudo corvus logs 200
```

(Docker : `docker logs corvus`. Agent : `journalctl -u corvus-agent -n 50 --no-pager`.)

## Accès et connexion

| Symptôme | Cause probable | Solution |
|---|---|---|
| Corvus ne démarre pas, message sur `BIND` | Adresse IP publique refusée | Utilisez `127.0.0.1` ou l'IP Tailscale (`100.x.y.z`) : [Sécurité](Securite) |
| Corvus refuse de démarrer, dossier de stockage introuvable | `CORVUS_STORAGE` pointe vers un disque non monté | Montez le disque, ou corrigez la variable |
| Impossible d'ouvrir `https://<machine>.<tailnet>.ts.net` | `tailscale serve` pas lancé, MagicDNS ou HTTPS non activés | `tailscale serve status`, puis [Tailscale et PWA](Tailscale-et-PWA) |
| Connexion refusée / WebSocket coupé juste après l'ouverture | Origine non autorisée | Ajoutez l'origine dans `CORVUS_ALLOWED_ORIGINS` (cas Docker) |
| « Trop d'essais » | Blocage de 15 min après 10 échecs | Attendez, vérifiez l'identifiant et l'heure de votre téléphone (TOTP) |
| Code TOTP toujours refusé | Heure du téléphone décalée, ou code déjà utilisé | Synchronisez l'heure ; attendez le code suivant |
| Administrateur unique qui a perdu son TOTP | | [Comptes et rôles](Comptes-et-roles#perdu-son-totp-) |
| Le jeton affiché au premier lancement ne permet plus de se connecter | Normal : il ne sert qu'à créer le premier compte | Connectez-vous avec votre compte et votre TOTP |
| Un jeton d'API `cvu_…` ne permet pas d'ouvrir l'interface | Normal : il vaut pour l'API seulement | Utilisez-le avec `Authorization: Bearer` |
| `403 SESSION_REQUIRED` avec un jeton | Normal depuis la 1.1 : créer un jeton, une passkey ou un compte, ou changer de mot de passe, exige une **session de navigateur** | Faites-le dans l'interface |
| Bandeau « Aucune passphrase maître » | Les secrets sont chiffrés avec une clé stockée à côté de la base | Définissez `CORVUS_MASTER_PASSPHRASE` : [Installation Linux](Installation-Linux) |
| `403` sur *Admin → Journal / Pare-feu / Comptes* ou sur l'historique de Rembobiner | Ces lectures exigent le rôle **opérateur** (1.1) | Demandez le droit à un administrateur |

## SSH, terminal, fichiers

| Symptôme | Cause probable | Solution |
|---|---|---|
| « Empreinte de clé d'hôte modifiée » | L'hôte a été réinstallé, ou quelqu'un se fait passer pour lui | **Vérifiez l'empreinte hors bande** avant d'accepter : `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` |
| Hôte « injoignable » | Machine éteinte, hors tailnet, pare-feu | Testez avec **Tester la connexion** ; les hôtes injoignables sont re-testés de plus en plus rarement (jusqu'à 15 min) |
| Le terminal ne se retrouve pas après une coupure | tmux non activé | Installez tmux sur l'hôte, cochez « tmux » dans la fiche |
| Authentification par agent SSH impossible | `SSH_AUTH_SOCK` absent du service | Utilisez une clé privée enregistrée dans Corvus |
| Le presse-papiers ne marche pas | Pas de HTTPS | Passez par `tailscale serve` |
| Envoi de fichier refusé | Fichier > `MAX_UPLOAD_MB` (1024 Mo) | Augmentez la variable |
| L'annulation de commande n'est pas proposée | Dossier courant inconnu (pas d'OSC 7) | [Barre de commande](Barre-de-commande#le-dossier-courant-osc-7) |

## Comparer, copier, partager

| Symptôme | Cause probable | Solution |
|---|---|---|
| Comparer : « Choisissez de 2 à 5 hôtes différents » | un seul hôte, des doublons ou plus de 5 | ajustez la sélection |
| Comparer : une colonne affiche une erreur | fichier absent (404), binaire (415), > 512 Ko (413), non UTF-8 | les autres hôtes sont quand même comparés |
| Une valeur affichée « •••••• » | valeur sensible masquée par le serveur | *Révéler les valeurs masquées* (journalisé) |
| Copie : `409` | le fichier existe (écrasement : cochez la case ; un dossier existant n'est jamais fusionné) | renommez ou supprimez la destination |
| Copie : `413` | plus que `COPY_MAX_MB` ou `COPY_MAX_FILES`, ou dossiers trop profonds | augmentez la limite ou copiez en plusieurs fois |
| Copie : `429` | 2 copies déjà en cours pour votre compte | attendez ou annulez-en une |
| Copie : « lien symbolique » | la source est un lien (jamais suivi) | copiez la cible elle-même |
| Partager : « Mise à jour nécessaire » | le navigateur n'a pas la dernière version | fermez et rouvrez l'application |
| Partager : « Connexion requise » | vous n'étiez pas connecté | connectez-vous, puis repartagez |
| Partager : « origine refusée » | requête venue d'un autre site (ou d'un navigateur qui n'envoie pas `Sec-Fetch-Site`) | repartagez depuis le menu Partager du système ; sinon signalez-le |
| Partager : rien sur iPhone | Safari ne gère pas le partage | [Raccourci iPhone](Raccourci-iPhone) |
| Raccourci iPhone : `409` | un fichier du même nom existe | ajoutez la date au nom |

## Mobile et PWA

| Symptôme | Solution |
|---|---|
| Pas d'option « Installer » sur iPhone | Utilisez Safari → Partager → Sur l'écran d'accueil, via **HTTPS** |
| Pas de notifications sur iPhone | iOS 16.4+, Corvus **installé** sur l'écran d'accueil, activation depuis l'app installée : [Notifications](Notifications) |
| Notification iPhone refusée (403) | Contact VAPID invalide : définissez `CORVUS_VAPID_SUBJECT` avec une adresse `mailto:` |
| Le terminal défile mal avec le doigt | Activez `mouse on` dans tmux : [Terminal sur mobile](Terminal-sur-mobile) |
| Après une mise à jour, l'ancienne interface s'affiche | Fermez et rouvrez l'application (le service worker se met à jour) |

## Docker

| Symptôme | Solution |
|---|---|
| `docker pull` : « denied » ou « not found » | Le paquet doit être **Public** sur GitHub : [Installation Docker](Installation-Docker) |
| Import Tailscale indisponible | Normal : pas de CLI `tailscale` dans l'image |
| Corvus injoignable depuis le tailnet | Utilisez `--network host`, puis `tailscale serve` sur l'hôte |

## L'agent

| Symptôme | Cause probable | Solution |
|---|---|---|
| L'enrôlement échoue : jeton invalide | Jeton expiré (15 min) ou déjà utilisé | Générez-en un nouveau dans *Agents → Installer un agent* |
| L'agent ne résout pas le nom `*.ts.net` | Cas de la machine qui héberge Corvus | `--server http://127.0.0.1:7680` : [Installation de l'agent](Agent-installation) |
| Le script d'installation refuse de s'exécuter | Pas root, ou version mal formée | Lancez avec `sudo`, et relisez la commande copiée |
| Hash incorrect au téléchargement | Fichier corrompu ou version absente | Le script s'arrête : relancez, ou vérifiez la release |
| Agent « hors ligne » | Service arrêté, réseau coupé, agent révoqué | `systemctl status corvus-agent`, `journalctl -u corvus-agent` |
| « fanotify : non » au démarrage | Droits complets absents | Installez `--full` : [Droits de l'agent](Agent-droits) |
| Radiographie : seuls les processus de root | `CAP_SYS_PTRACE` absente | Droits complets |
| Prévisualiser indisponible | Agent pas root, ou lancé sans `--allow-preview` | [Prévisualiser](Previsualiser) |
| Trop d'alertes sur un nouvel hôte | Apprentissage en cours (14 jours) | Triez la liste « À examiner » avec **Autoriser** |
| Faux positif anti-ransomware | Dépôt massif d'archives (zip, jpg) | Normal : une rafale de fichiers aléatoires ressemble à un chiffrement |
| Isolement : plus d'accès à l'hôte | | Console : `sudo nft delete table inet corvus_isolate` ; il se lève seul à l'expiration : [Isolement](Isolement-reseau) |

## Sauvegarde et stockage

| Symptôme | Solution |
|---|---|
| Alerte d'espace disque | Réduisez la rétention ([Configuration](Configuration)) ou déplacez les données sur un SSD |
| Restauration « en attente » | Elle s'applique **au prochain démarrage** : cliquez sur Redémarrer |
| Secrets illisibles après une restauration | La passphrase maître doit être la même qu'avant |

## Toujours bloqué ?

Ouvrez une issue sur <https://github.com/spp4tme/Corvus-/issues> avec : la version de Corvus, le système, les dernières lignes du
journal (sans secret), et ce que vous attendiez.
