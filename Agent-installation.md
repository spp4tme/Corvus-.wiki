# Installation de l'agent

## En une commande (recommandé)

Dans Corvus : écran **Agents → « Installer un agent »**, choisissez l'hôte (et cochez **« Droits complets »** si vous voulez
Prévisualiser, la restauration, le gel de processus et l'isolement). Corvus affiche une commande à coller sur l'hôte :

```bash
curl -fsSL https://<corvus>/api/agent/install.sh | sudo sh -s -- --server https://<corvus> --token <jeton> [--full]
```

Le script (lisible à l'adresse `/api/agent/install.sh`, **sans aucun secret** : le jeton est à usage unique et valable 15 minutes) :

1. détecte x86_64 ou aarch64 ;
2. télécharge le binaire de la release **qui correspond à la version de votre Corvus** ;
3. **vérifie son SHA-256** (`SHA256SUMS`) ;
4. installe l'unité systemd (et `full.conf` avec `--full`) ;
5. enrôle l'agent et le démarre.

### Options du script

| Option | Effet |
|---|---|
| `--server URL` | Adresse de votre Corvus |
| `--token JETON` | Jeton d'enrôlement à usage unique |
| `--full` | Installe aussi les droits complets ([détails](Agent-droits)) |
| `--dry-run` | Affiche ce qui serait fait **sans rien modifier** : essayez-le d'abord |

Le script refuse de s'exécuter sans être root et refuse un numéro de version mal formé.

## Hôte « agent seul » (sans SSH)

Dans **Hôtes → Ajouter**, choisissez la méthode d'authentification **« Aucune (agent seul) »** : seul l'**alias** est obligatoire (l'adresse est facultative), **sans utilisateur, mot de passe ni clé**.
Puis **Agents → Installer un agent** : l'hôte est proposé, et l'agent s'y enrôle comme d'habitude. Utile pour un PC Windows ou un Mac que vous ne voulez pas ouvrir en SSH.

- **Ce qui marche** : tout ce que fait l'agent (métriques, processus, fichiers surveillés, Rembobiner, Radiographie).
- **Où le voir** : **Supervision** (métriques : CPU, mémoire, disques, réseau ; rafraîchies toutes les 30 s), **Radiographie** (processus), **Rembobiner** (changements des dossiers surveillés). La carte de l'hôte a des raccourcis.
  Il n'y a **pas** de navigateur de fichiers : « Fichiers » passe par SSH. Sous Windows, l'agent ne surveille par défaut que `C:\ProgramData\ssh` et `C:\Windows\System32\drivers\etc` : Rembobiner reste vide tant qu'un de ces fichiers ne change pas.
- **Ce qui est désactivé** : terminal, fichiers, Git, Docker, supervision par SSH, copie d'hôte à hôte (le serveur répond `409 AGENT_ONLY`, **aucune connexion SSH n'est tentée**). Ces écrans ne proposent pas l'hôte.
- **Aucun secret SSH** n'est enregistré. Passer un hôte existant en « agent seul » **efface** son mot de passe ou sa clé : l'interface demande une confirmation, et le serveur l'exige (`confirm: true`).
- Pour lui donner un accès SSH plus tard : modifiez l'hôte, choisissez une autre méthode et renseignez adresse, utilisateur et secret.
- Création et changement de méthode : **administrateur** seulement.

## Windows et macOS

L'agent existe aussi pour **Windows (x64)** et **macOS** (expérimental), en **lecture seule** : voir [Installation sur Windows et macOS](Installation-Windows-et-macOS). Le même écran **Installer un agent** propose la commande de chaque système ; `--full` n'existe que sous Linux (le script macOS le refuse). Binaires publiés : `corvus-agent-<v>-windows-x86_64.exe`, `-macos-aarch64`, `-macos-x86_64`, tous dans `SHA256SUMS`.

## Installation manuelle (sans le script)

```bash
# 1. Le binaire : depuis la release (x86_64 ou aarch64), vérifié par SHA256SUMS…
V=1.1.0; A=$(uname -m)      # x86_64 ou aarch64
curl -fLO https://github.com/spp4tme/Corvus-/releases/download/v$V/corvus-agent-$V-linux-$A
curl -fLO https://github.com/spp4tme/Corvus-/releases/download/v$V/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing && sudo install -m 755 corvus-agent-$V-linux-$A /usr/local/bin/corvus-agent
#    … ou compilé soi-même (Rust) :
#    cd agent && cargo build --release        # binaire statique avec la cible *-unknown-linux-musl

# 2. Dans Corvus : écran Agents → « Installer un agent » → un jeton à usage unique (15 min) s'affiche.
#    (API équivalente : POST /api/agents/enrollments {"hostId":"…"} avec un jeton d'API administrateur.)

# 3. Sur l'hôte : enrôler, puis démarrer le service
sudo corvus-agent enroll --server https://<machine>.<tailnet>.ts.net --token <jeton>
sudo cp deploy/agent/corvus-agent.service /etc/systemd/system/ && sudo systemctl enable --now corvus-agent
```

## L'agent sur la machine qui héberge Corvus

Une machine ne résout pas toujours son propre nom MagicDNS. Utilisez alors `--server http://127.0.0.1:7680` (le trafic ne quitte pas
la machine). Avec le script :

```bash
CORVUS_AGENT_SERVER=http://127.0.0.1:7680 sudo -E sh install.sh …
```

## Vérifier

```bash
systemctl status corvus-agent
journalctl -u corvus-agent -n 20 --no-pager
```

Vous devez voir « connecté à Corvus (agent …) » et la ligne de surveillance. Dans Corvus, l'agent apparaît **en ligne** dans l'écran
*Agents* avec ses capacités.

## Problèmes courants

Voir [Dépannage](Depannage) (jeton expiré, nom introuvable, agent hors ligne…).

## Mise à jour et retrait

Voir [Mise à jour et désinstallation](Mise-a-jour-et-desinstallation).
