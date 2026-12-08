# Limites connues

Corvus dit ce qu'il n'a **pas** validé. Le détail daté est dans [`docs/suite-pi.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/suite-pi.md).

## Validation

**Automatique** : plus de 170 tests Node (unitaires, bout en bout face à un sshd de test en pur JS, comptes, passkeys, interface avec un
vrai navigateur) et 33 tests Rust, exécutés par la CI sur Linux **x86_64 et ARM64**, plus un job contre un **vrai OpenSSH**.

**Sur un Raspberry Pi réel** (Ubuntu 24.04, Node 24) : suite complète, onglet Admin avec règle sudoers, sauvegarde / restauration /
redémarrage, agent sous systemd (enrôlement, `wss://` via Tailscale Serve, coupure et reconnexion sans doublon), passkey et notification
push sur un iPhone, démonstration du faux ransomware avec restauration complète, **fanotify** (écrivain exact, programmes de moins de
2 s), **isolement réseau** (API, bouton de l'interface, levée automatique).

**Pas encore éprouvé** :

| Sujet | Précision |
|---|---|
| Installation en une commande de l'agent | Vérifiée par tests et en `--dry-run` ; pas encore exécutée en root sur une machine vierge |
| Image Docker | Contenu vérifié dans un chroot ; pas de vrai `docker run` (volume `/data`, `HEALTHCHECK`) |
| Installation systemd complète | Pas sur machine vierge ni sous Fedora, Arch, openSUSE |
| `deploy/windows/install-windows.ps1` | Essayé sur un Windows 11 (2026-11-28) après correction de trois défauts (serveur qui mourait, port 7680 pris par Windows, `-Uninstall` incomplet) ; pas essayé après un redémarrage de Windows |
| Agent Windows : service et `install.ps1` | **Essayés pour de vrai** le 2026-11-28 sur un Windows 11 (installation, service sous `NT SERVICE\CorvusAgent`, agent en ligne, redémarrage après crash, désinstallation), contre un serveur local en HTTP. Pas essayés via Tailscale / HTTPS, ni sur un second PC |
| Hôte « agent seul » | Testé avec le **vrai binaire de l'agent** (Windows : enrôlement, en ligne, métriques, Radiographie), un faux port SSH et un vrai navigateur ; pas essayé avec l'agent sur Linux ou macOS réels ni via Tailscale / HTTPS |
| Agent macOS | **Jamais essayé sur un Mac réel** (binaire, `install.sh`, LaunchDaemon) : compilé et testé par la CI sur des runners GitHub seulement. Non signé |
| Hôtes Windows par SSH | **Essayés contre un vrai OpenSSH pour Windows** (Win32-OpenSSH, clé, 2026-11-28) : détection, refus POSIX, SFTP, chemins `/C:/…`, terminal ConPTY. Pas essayés avec le service `sshd` fourni par Windows ni avec un mot de passe |
| Hors Linux | Pas d'écrivain exact (fanotify), ports, services, restauration, gel/arrêt de processus, isolement réseau, prévisualisation, anti-ransomware |
| Limiteur de débit | Plafonds (1200/min par compte, 2400/min par IP, 10/min sauvegardes) non mesurés sous un usage réel intensif ; WebSockets non soumis |
| SSD externe | Un vrai disque externe n'a pas été essayé |
| Migration depuis la 0.1 | Non essayée sur une vraie installation |
| Isolement réseau | Liaison **relayée (DERP)**, **hôte distant**, et levée automatique avec la **durée par défaut (15 min)** depuis l'interface |

## L'agent : fanotify, pas eBPF

Avec les droits complets (`CAP_SYS_ADMIN`), l'agent utilise **fanotify** : il nomme l'écrivain exact d'un fichier (même mort depuis) et
voit les programmes lancés en moins de 2 s ; une écriture déclenche aussitôt un balayage. Sans ces droits, il retombe sur le balayage
(3 à 10 s) et la lecture de `/proc` toutes les 2 s : un programme de moins de 2 s n'est pas vu, l'écrivain est une estimation.

- **eBPF** n'est pas utilisé : il exigerait Rust nightly et `bpf-linker`.
- À l'`exec`, on connaît le programme mais **pas encore ses arguments**.
- Le connecteur de processus du noyau (netlink) n'est pas disponible sur le noyau du Raspberry Pi de test (`CONFIG_PROC_EVENTS` absent) :
  c'est `FAN_OPEN_EXEC` qui est utilisé.
- Fichiers **> 512 Ko** : suivis sans contenu, **non restaurables**.
- **Isolement réseau** : dépend du marquage `0x80000` de `tailscaled` ; testez d'abord sur un hôte non critique, avec un accès console.

## Playbooks (1.3)

| Sujet | Précision |
|---|---|
| Exécution sur un vrai hôte | Les [playbooks](Playbooks) n'ont été exécutés que contre le **faux sshd** (un vrai `bash`), **jamais** sur un vrai OpenSSH Linux, un Raspberry Pi ou un hôte distant |
| Webhooks | Entrant essayé en **local (HTTP)**, pas à travers Tailscale Serve / HTTPS ; sortant essayé contre un serveur HTTP de test, **pas avec n8n réel** |
| Cron | Heure d'été / d'hiver testée avec **Paris et New York** ; pas les fuseaux à décalage de 30 minutes ni l'hémisphère sud |
| Prévisualisation « danger » | Testée avec un **agent simulé**, pas avec un vrai agent Linux aux droits complets |
| Masquage des secrets | Reconnaît les formes courantes (brute, quotes, JSON, URL, base64, hexadécimal) ; **une commande qui encode elle-même le secret** (rot13, découpage…) peut le contourner |
| Webhook sortant | Les adresses sont contrôlées à la configuration et **avant chaque envoi** ; une résolution DNS qui changerait entre les deux n'est pas couverte |
| Secrets dans un paramètre | Les **valeurs de paramètres** sont conservées dans l'historique : n'y mettez pas de secret (utilisez `{{secret.NOM}}`) |
| Reprise | Pas de reprise après échec (volontaire) ; pas de planification des playbooks « danger » (volontaire) |

## Nouveautés 1.1

- **Partager vers Corvus** : **iPhone / iPad non pris en charge** (Safari ne permet pas à une application web de recevoir un partage) : utilisez le [Raccourci iPhone](Raccourci-iPhone).
  Sur Android et ordinateur, la fonction est testée par des tests automatiques mais **n'a pas été essayée sur un vrai téléphone** ; en particulier, le refus des dépôts venus d'un
  autre site s'appuie sur l'en-tête `Sec-Fetch-Site`, dont la valeur pour le menu Partager n'a pas été observée.
- **Boutons des notifications** : seule la logique est testée ; l'affichage n'a pas été vérifié sur un vrai appareil (iOS les ignore).
- **Notifications par événement (1.4.2)** : testées automatiquement et l'écran Réglages dans Chrome ; la réception sur un vrai téléphone n'a pas été
  vérifiée. Les files des appareils sont en mémoire : un redémarrage de Corvus oublie les notifications pas encore récupérées.
- **Copie d'hôte à hôte** : testée contre le faux serveur SFTP ; les droits d'origine (`chmod`) ne sont donc pas vérifiés, ni le comportement contre un vrai OpenSSH.
- **Comparer** : 512 Ko et 20 000 lignes par fichier ; texte UTF-8 seulement.
- **Recherche dans les replays** : texte cherché tel quel (pas d'expression régulière) ; sur de très longues sessions ou beaucoup de sessions, la recherche s'arrête à son budget de temps et demande d'affiner.

## Sécurité : ce qui reste ouvert

Détails dans l'[audit 1.1.0](https://github.com/spp4tme/Corvus-/blob/main/docs/audit-1.1.0.md) :

- un **lecteur** lit tout ce que le compte SSH de l'hôte peut lire (fichiers, processus, journaux Docker, git) ;
- les **jetons d'API** n'expirent pas et n'ont pas de portée (ils ne peuvent plus se reproduire) : révoquez-les ;
- dix échecs de connexion avec un nom de compte le **bloquent 15 minutes** pour tout le monde ;
- la restauration d'une **sauvegarde** n'est pas bornée en taille (administrateur seulement, sauvegarde chiffrée) ;
- `GET /api/auth/status` indique la version de Corvus sans authentification ;
- le **proxy web** n'authentifie pas les certificats des services du tailnet (le transport reste protégé par WireGuard).
- les **démons critiques** jamais gelés sont reconnus par **nom + dossier système** : un programme malveillant installé par root dans
  `/usr` sous le nom `postgres` ne serait pas gelé automatiquement (root peut de toute façon bien pire). La liste est fixe, non réglable ;
  hors de cette liste, une autre base de données ou un service maison peut encore être gelé automatiquement à tort. Le refus de gel
  (serveur et agent) est couvert par des tests automatiques, **pas encore observé sur une machine réelle**.

## Usage

- **Certificats SSH de courte durée** : reportés. La bibliothèque `ssh2` (1.17) ne sait pas s'authentifier par certificat OpenSSH.
- **Passkeys** : exigent HTTPS sur un nom de domaine (`https://<machine>.<tailnet>.ts.net`) ou `localhost` ; l'attestation (modèle
  d'authentificateur) n'est pas vérifiée.
- **QR code TOTP** : il n'y en a pas (aucune dépendance ajoutée) : lien `otpauth://` ou saisie manuelle de la clé.
- **Terminaux** : ils survivent aux coupures du navigateur, mais pas à un redémarrage de Corvus ni à une coupure SSH. Seul **tmux**
  permet de retrouver la session dans ces cas.
- **SSH** : pas de rebond (ProxyJump), pas de redirection de ports, pas de 2FA / TOTP côté hôte (keyboard-interactive ne répond qu'avec le
  mot de passe). L'authentification « agent » exige `SSH_AUTH_SOCK` dans l'environnement du service.
- **Supervision** : suppose un hôte **Linux** (`/proc`) ; macOS et BSD sont partiels. Pas de `docker stats` ; les logs Docker se
  rafraîchissent à la demande.
- **Éditeur** : simple zone de texte, 2 Mo maximum, **UTF-8 uniquement**, pas de coloration syntaxique.
- **Proxy web** : servi sous un chemin préfixé, dans un bac à sable sans cookies. Les applications qui exigent une connexion par cookie ou
  des chemins absolus s'affichent mal ; ouvrez-les alors directement via `http://machine:port` sur le tailnet.
- **Import Tailscale** et **origine MagicDNS automatique** : exigent le CLI `tailscale` sur la machine Corvus (absent de l'image Docker).
- **Sans HTTPS** : le presse-papiers (coller, OSC 52) passe par une boîte de saisie, pas de push, pas d'installation PWA sur iOS.
- **Dictée vocale** : Chrome, Edge et Safari seulement (pas Firefox) ; la reconnaissance peut passer par les serveurs du navigateur.
- **CSP** : `style-src 'unsafe-inline'` est nécessaire pour xterm.js (les scripts restent stricts).
- **Claude Code** : testé contre un **faux** `tmux` et un **faux** `claude` ; l'enchaînement réel est à essayer sur un hôte. Une session Claude
  est une session tmux : un `claude` qui se termine ferme la session.
- **Host keys** : en TOFU, la toute première connexion fait confiance à la clé présentée.
- **Annulation de commande** : ne couvre que les fichiers déductibles des arguments (voir [Barre de commande](Barre-de-commande)).
- **Prévisualisation** : réseau, bases de données, services et processus ne sont pas simulés (voir [Prévisualiser](Previsualiser)).

## Conformité et mises à jour (1.4)

- **Distributions** : les contrôles, les analyseurs de mises à jour et les corrections ont été écrits d'après la documentation des outils et essayés sur des **sorties simulées** (Debian, Fedora, Alpine, Arch, SUSE) et avec un faux `sshd` (vrai `bash`). **Aucune vraie machine Debian, Fedora, Alpine, Arch ou SUSE n'a été testée.**
- **Pas un référentiel** : une trentaine de contrôles inspirés de bonnes pratiques ; ils n'atteignent aucune certification et ne remplacent pas un audit. Pas de service de vulnérabilités externe, pas d'analyse des applications, pas de scanner de ports externe.
- **Sans `sudo -n`** : les contrôles qui lisent des fichiers de root (`/etc/shadow`, `sudoers`, configuration SSH effective, règles du pare-feu) sont « non vérifiables ». `sudoers.d/` n'est pas lu.
- **Linux seulement** : hôtes Windows et « agent seul » non applicables (grisés).
- **Mises à jour** : redémarrage nécessaire non détecté hors `apt` et `dnf` ; mises à jour de sécurité identifiées pour `apt`, `dnf` et `zypper` seulement ; « sécurité seulement » impossible avec `apt`, `yum`, `apk`, `pacman`. L'analyse repose sur le cache de l'hôte (aucune actualisation).
- **Instantané avant mise à jour** (Proxmox, Rembobiner) : **non intégré**, l'option est refusée.
- **Sortie des mises à jour** : conservée en mémoire seulement (perdue au redémarrage de Corvus) ; au redémarrage, une application en cours est marquée « interrompue » (la transaction, elle, a pu se terminer sur l'hôte).
- **Retour arrière** : la minuterie de l'hôte est un `sleep` détaché ; elle ne survit pas à un redémarrage de l'hôte. Sa fiabilité sur un vrai `sshd` n'a pas été éprouvée (testée avec un hôte simulé). Depuis la 1.4.4, le filet vit dans `/var/lib/corvus-rb-<identifiant>/` (root, 700) et plus dans `/var/tmp` : **jamais essayé sur un vrai hôte**, ni avec un compte local réellement hostile ; la création `mkdir -m 700`, la vérification du propriétaire (`stat -c`) et de la ligne de commande de la minuterie (`/proc/<pid>/cmdline`) ne sont exécutées pour de bon que par la CI Linux (sous Git Bash/Windows, les modes POSIX ne sont pas émulés). Les hôtes sans `/proc` ou sans `stat -c` (certains BusyBox très anciens) refusent la correction : elle échoue fermée, sans rien modifier.
- **Corrections** : jamais automatiques ; elles exigent l'administrateur de l'hôte et l'interrupteur général des playbooks.
