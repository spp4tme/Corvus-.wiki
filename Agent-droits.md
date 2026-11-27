# Droits de l'agent : tout est opt-in

L'unité de base `deploy/agent/corvus-agent.service` n'accorde **aucun privilège** (système en lecture seule) : métriques, surveillance
des dossiers autorisés et lecture de `/proc` fonctionnent. Les actions qui modifient le système demandent un **drop-in systemd** à
installer en connaissance de cause.

| Fonction | Droits nécessaires | Fichier |
|---|---|---|
| Métriques, surveillance, Radiographie en lecture | aucun | `corvus-agent.service` |
| Prévisualiser | root + `--allow-preview` | `corvus-agent-preview.conf` |
| Prévisualiser, restaurer, geler / arrêter un processus, isoler le réseau, fanotify | root + capacités (`CAP_SYS_ADMIN`, `CAP_KILL`, `CAP_NET_ADMIN`…) | **`corvus-agent-full.conf`** |

> **Windows et macOS** : l'agent n'y a que des actions de **lecture** (`xray.live`) ; les droits ci-dessous sont propres à Linux. Sous macOS le LaunchDaemon tourne en root (pour lire `/private/etc`), sous Windows le service tourne sous un compte virtuel sans privilège.

## Installer les droits complets

Avec le script d'installation : option `--full` ([Installation de l'agent](Agent-installation)). À la main :

```bash
sudo mkdir -p /etc/systemd/system/corvus-agent.service.d
sudo cp deploy/agent/corvus-agent-full.conf /etc/systemd/system/corvus-agent.service.d/full.conf
sudo systemctl daemon-reload && sudo systemctl restart corvus-agent
```

Chaque droit est expliqué en commentaire dans le fichier. `CAP_SYS_ADMIN` sert notamment à **fanotify** (écrivain exact, programmes de
moins de 2 s).

## Revenir en arrière

Supprimez `full.conf`, puis `daemon-reload` et `restart` :

```bash
sudo rm /etc/systemd/system/corvus-agent.service.d/full.conf
sudo systemctl daemon-reload && sudo systemctl restart corvus-agent
```

## Ce que chaque droit permet

Chaque droit est aussi expliqué en commentaire dans `corvus-agent-full.conf`.

| Droit | Utilisé pour |
|---|---|
| `CAP_SYS_ADMIN`, `CAP_SYS_CHROOT`, `CAP_MKNOD`, `CAP_SETUID`, `CAP_SETGID`, `CAP_SETPCAP` | Bac à sable de [Prévisualiser](Previsualiser) |
| `CAP_SYS_ADMIN` (aussi) | **fanotify** : écrivain exact d'un fichier, programmes de moins de 2 s |
| `CAP_CHOWN`, `CAP_FOWNER`, `CAP_DAC_OVERRIDE`, `CAP_DAC_READ_SEARCH` | Restaurer ou lire des fichiers de tout propriétaire ([Rembobiner](Rembobiner)) |
| `CAP_KILL` | Geler, dégeler, arrêter un processus d'un autre utilisateur |
| `CAP_SYS_PTRACE` | Lire `/proc/<pid>/exe` des processus des autres utilisateurs (sans elle, la Radiographie ne liste que ceux de root) |
| `CAP_NET_ADMIN` (+ `AF_NETLINK`) | Poser la table nftables d'[isolement](Isolement-reseau) |
| `PrivateTmp=no`, `ProtectHome=no`, `ProtectSystem=no` | Voir `/tmp` et `/home` tels qu'ils sont : prévisualisation et restauration exactes |

`CAP_SETUID` et `CAP_SETGID` sont aussi **ambiantes** : sans cela, la prévisualisation « en tant qu'un utilisateur » échoue.

**Contrepartie honnête** : avec ce drop-in, l'agent est bien plus puissant qu'avec l'unité de base. Il n'exécute jamais de commande reçue du
serveur : seules des actions nommées et validées existent ([Protocole](Agent-protocole)).

## Principe de précaution

- Commencez **sans** `--full` : surveillance, Rembobiner en lecture, Radiographie.
- N'ajoutez les droits complets que sur les hôtes où vous voulez réellement restaurer, geler ou isoler.
- Les actions les plus lourdes (gel automatique, isolement automatique) sont en plus **désactivées par défaut, hôte par hôte**, dans
  Corvus.
