# Installation sur Linux : serveur, PC, Raspberry Pi

**Un seul script** pour toutes les distributions avec systemd : Debian, Ubuntu, Raspberry Pi OS, Fedora, RHEL / Rocky / Alma,
openSUSE, Arch, en **x86_64 ou arm64**.

```bash
# 1. Corvus (git : sudo apt install -y git  /  sudo dnf install -y git)
git clone https://github.com/spp4tme/Corvus-.git ~/corvus && cd ~/corvus
sudo ./deploy/install-linux.sh

# 2. Y accéder depuis votre téléphone ou votre PC : voir « Accéder à Corvus » ci-dessous
```

Vous pouvez aussi partir de l'archive d'une [release](Releases-et-paquets) : `tar xzf corvus-*.tar.gz && cd corvus-* && sudo ./deploy/install-linux.sh`.

## Ce que fait le script

- installe Node.js 22.13+ depuis **nodejs.org**, avec vérification SHA256 et sans `curl | bash` (seulement si votre système n'en a
  pas déjà un assez récent) ;
- crée l'utilisateur système `corvus` ;
- copie le code dans `/opt/corvus` et les données dans `/var/lib/corvus` (mode 700) ;
- crée la configuration dans `/etc/corvus/corvus.env` (mode 640) ;
- installe l'unité **systemd durcie** `corvus.service` (`deploy/corvus.service`) et l'active ;
- installe la commande d'administration **`corvus`** ;
- affiche le token d'accès.

Corvus n'écoute qu'en **127.0.0.1:7680** : rien n'est exposé sur le réseau tant que vous ne le décidez pas.

### Passphrase maître : avertissement bloquant

Sans `CORVUS_MASTER_PASSPHRASE`, les mots de passe et clés SSH de vos hôtes sont chiffrés avec une clé stockée **à côté de la base** : copier le dossier de
données suffit à les lire. Le script ne laisse donc pas passer cela en silence :

- **avec un terminal** : il propose de définir la passphrase (12 caractères au moins, sans `"` `'` `\`), ou exige de taper « **je comprends** » pour continuer sans ;
- **sans terminal** (`curl | sudo sh`, automatisation) : la **première installation s'arrête**, sauf si vous passez `--accept-no-passphrase` ; une mise à jour
  d'une installation existante continue en affichant l'avertissement.

Gardez la passphrase dans un gestionnaire de mots de passe : sans elle, les secrets sont perdus. Après coup : ajoutez `CORVUS_MASTER_PASSPHRASE="…"` dans
`/etc/corvus/corvus.env` puis `sudo corvus restart` (migration automatique). Tant qu'elle manque, un **bandeau** s'affiche aux administrateurs.

## Accéder à Corvus

| Méthode | Commande | Quand l'utiliser |
|---|---|---|
| **Tailscale** (recommandé) | `curl -fsSL https://tailscale.com/install.sh \| sh && sudo tailscale up`<br>`sudo tailscale serve --bg --https=443 http://127.0.0.1:7680` | HTTPS valide, téléphone, PWA, notifications push |
| **Tunnel SSH** (rien à installer) | `ssh -L 7680:127.0.0.1:7680 utilisateur@serveur`, puis <http://127.0.0.1:7680> | Test rapide depuis un PC ; pas de HTTPS, donc pas de push ni de PWA iOS |

Détails : [Tailscale et PWA](Tailscale-et-PWA).

## Administration

```bash
sudo corvus token            # afficher le token d'accès
sudo corvus rotate-token     # nouveau token, re-chiffrement des secrets, sessions révoquées
sudo corvus journal-head     # empreinte de tête du journal d'audit : à noter AILLEURS que sur ce serveur
sudo corvus status           # état du service
sudo corvus logs 200         # 200 dernières lignes du journal
sudo corvus restart
sudo nano /etc/corvus/corvus.env && sudo corvus restart    # configuration
```

## Recommandations

- **Définissez `CORVUS_MASTER_PASSPHRASE`** dans `/etc/corvus/corvus.env`. Sans passphrase, les secrets sont chiffrés avec une clé
  dérivée du token, stocké dans le même dossier : voler `/var/lib/corvus` donnerait accès aux secrets.
- Pour la reprise de session, installez **tmux** sur chaque machine cible (`sudo apt install tmux`), puis cochez « tmux » dans la
  fiche de l'hôte.
- Gardez une **sauvegarde chiffrée** hors de la machine : [Stockage et sauvegardes](Stockage-et-sauvegardes).

## Options du script

```bash
sudo ./deploy/install-linux.sh --no-service        # copie + dépendances, sans systemd
sudo ./deploy/install-linux.sh --accept-no-passphrase   # installer sans passphrase maître, sans question (déconseillé)
sudo NODE_MAJOR=22 ./deploy/install-linux.sh       # version de Node.js installée si absente
sudo ./deploy/install-linux.sh --uninstall         # retire service et code, garde les données
sudo ./deploy/install-linux.sh --uninstall --purge # … et supprime aussi les données
```

`deploy/install-pi.sh` est conservé comme alias de `install-linux.sh`. Sans systemd (Alpine, conteneur), utilisez `--no-service`
ou [Docker](Installation-Docker).

## Mise à jour

Voir [Mise à jour et désinstallation](Mise-a-jour-et-desinstallation).

## Ce qui est validé

L'installation complète a été essayée sur un Raspberry Pi réel (Ubuntu 24.04, Node 24). Elle n'a **pas encore** été éprouvée sur une
machine vierge ni sous Fedora, Arch ou openSUSE : voir [Limites connues](Limites-connues).
