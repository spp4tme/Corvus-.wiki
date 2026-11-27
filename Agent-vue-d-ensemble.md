# L'agent Corvus : vue d'ensemble

<p align="center"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/agents.png" alt="Écran Agents : agent en ligne et ses capacités" width="760"></p>

Par défaut, Corvus travaille **uniquement par SSH**, sans rien installer sur les hôtes. L'**agent** (dossier `agent/`, écrit en Rust) est un
petit programme **facultatif** : un binaire statique de 3 Mo qui se connecte **vers** Corvus. **Aucun port n'est ouvert sur l'hôte.**

Il débloque les fonctions de défense :

| Fonction | En une phrase |
|---|---|
| [Rembobiner](Rembobiner) | Revenir à l'état des fichiers surveillés à un instant donné |
| [Prévisualiser](Previsualiser) | Voir ce qu'une commande risquée changerait, avant de l'exécuter pour de bon |
| [Radiographie et empreinte du normal](Radiographie-et-empreinte) | Qui a lancé quoi ; alerte sur tout ce qui sort de l'ordinaire |
| [Anti-ransomware](Anti-ransomware) | Fichiers pièges, détection de chiffrement en rafale, réaction |
| [Isolement réseau](Isolement-reseau) | Couper l'hôte du réseau, sauf Tailscale et Corvus |

**Systèmes** : Linux (toutes les fonctions), **Windows** et **macOS** (lecture seule : métriques, processus, fichiers ; macOS expérimental). Voir [Installation sur Windows et macOS](Installation-Windows-et-macOS).

## Sécurité de l'agent

- La **clé privée ne quitte jamais l'hôte** (paire Ed25519 générée à l'enrôlement, fichier en mode 0600, ou ACL restrictive sans héritage sous Windows ; le fichier est protégé **avant** d'y écrire la clé).
- L'authentification est **mutuelle** : l'agent vérifie que c'est bien **votre** Corvus qui répond, un faux serveur ne peut pas se faire
  passer pour lui.
- Corvus ne peut lui envoyer **aucune commande shell** : seulement des **actions nommées**, validées une à une côté agent.
- Tout est **opt-in** : l'unité de base n'accorde aucun privilège, les droits supplémentaires s'ajoutent en connaissance de cause
  ([Droits de l'agent](Agent-droits)).
- Les fichiers secrets (`/etc/shadow`, clés SSH d'hôte, `*.key`…) sont suivis **sans que leur contenu soit jamais copié**.

Protocole complet : [Protocole de l'agent](Agent-protocole).

## Comment ça marche

```mermaid
sequenceDiagram
    participant H as Hôte (agent)
    participant C as Corvus
    Note over H,C: Enrôlement unique : jeton à usage unique, 15 min
    H->>C: POST /api/agent/enroll (clé publique Ed25519)
    C-->>H: identifiant + clé publique de Corvus
    Note over H,C: Chaque connexion : authentification mutuelle
    H->>C: WebSocket sortant (wss)
    C->>H: hello (défi)
    H->>C: auth (signature + défi de l'agent)
    C-->>H: auth_ok (signature)
    H->>C: événements, métriques (tampon local + acquittement)
    C-->>H: actions nommées (restaurer, geler, isoler…)
```

- L'agent garde un **tampon SQLite local** : après une coupure, il renvoie tout ce qui n'a pas été acquitté, **sans doublon**.
- Il se reconnecte seul (1 s, 2 s, 4 s… jusqu'à 30 s).
- Une seule connexion par agent ; un agent révoqué est déconnecté.

## Surveillance : fanotify ou balayage

| | Avec les droits complets (`CAP_SYS_ADMIN`) | Sans |
|---|---|---|
| Fichiers | **fanotify** : l'écrivain exact est désigné (même mort depuis), balayage immédiat à chaque écriture | Balayage toutes les 10 s (3 s avec fichiers pièges) |
| Programmes | Lancements vus **instantanément**, même de moins de 2 s | Lecture de `/proc` toutes les 2 s : un programme de moins de 2 s n'est pas vu |
| Écrivain d'un fichier | Exact | Estimation (les 3 processus qui ont le plus écrit) |

L'agent annonce ses capacités à Corvus : `fanotify`, `procEvents`, les actions disponibles. L'écran *Agents* les affiche.
**eBPF n'est pas utilisé** : il exigerait Rust nightly et `bpf-linker`.

Au démarrage, l'agent écrit dans son journal une ligne comme :

```
surveillance : ["/etc", "/var/spool/cron"] (fanotify : oui, exec instantanés : oui)
```

## Ce que l'agent surveille

- les fichiers des dossiers surveillés (`/etc` et les crontabs par défaut ; option `--watch`) ;
- les **ports en écoute**, les **services systemd**, les **paquets** (journal dpkg) ;
- les **processus** et les **connexions** réseau ;
- les **métriques** (mêmes noms que la supervision SSH : `cpu`, `mem`, `swap`, `load1`, `temp`, `df:/`…).

## Options en ligne de commande

| Option | Rôle |
|---|---|
| `--dir` | Dossier de l'agent (identité, tampon) |
| `--watch a,b` | Dossiers surveillés |
| `--canary a,b` | Dossiers où poser des fichiers pièges |
| `--ransom-threshold N` | Seuil de fichiers suspects en 30 s (20 par défaut) |
| `--scan-interval s` | Intervalle de balayage |
| `--interval s` | Intervalle des métriques |
| `--allow-preview` | Autorise la prévisualisation (root requis) |
| `--isolate-allow ip,…` | Adresses toujours joignables pendant l'isolement |

Sous-commande : `corvus-agent enroll --server <url> --token <jeton>`.

Installation : [Installation de l'agent](Agent-installation).
