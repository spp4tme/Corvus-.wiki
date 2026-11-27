# Architecture et structure du dépôt

## Vue d'ensemble

```mermaid
flowchart LR
    subgraph Navigateur
      P["PWA vanilla JS<br/>modules ES, sans build"]
    end
    subgraph Corvus["Corvus (Node.js)"]
      X["Express 5 + ws"]
      S["ssh2 (pool + TOFU)"]
      DB[("SQLite<br/>node:sqlite")]
      V["Coffre AES-256-GCM"]
      AG["Passerelle agents"]
    end
    subgraph Hôtes
      SSH["sshd"]
      AGT["Agent Rust"]
    end
    P -- "HTTPS + WebSocket" --> X
    X --> S -- "SSH / SFTP" --> SSH
    X --> DB
    X --> V
    AGT -. "wss sortant" .-> AG --> DB
```

## Choix techniques

| Sujet | Choix | Pourquoi |
|---|---|---|
| Serveur | Node.js ≥ 22.13, Express 5, `ws`, `ssh2` | Sobre, sans compilation native |
| Base | SQLite via `node:sqlite` (intégré à Node) | Aucune dépendance native, un seul fichier |
| Interface | JavaScript vanilla, modules ES, **pas de build** | Lisible, léger, vérifiable |
| Terminal | xterm.js | Standard |
| Agent | Rust, binaire statique musl (x86_64, aarch64) | 3 Mo, sans dépendance à l'hôte |
| Dépendances | 100 % JavaScript côté serveur (`npm run check:pure`) | Installation sans compilateur |
| IA | **Aucune** dans l'application | Règles et statistiques seulement |

## Structure du dépôt

```
server/                 Backend Node.js (Express + ws + ssh2)
  index.js              Point d'entrée (npm start)
  app.js                Assemblage HTTP/WebSocket, sécurité transverse
  config.js             Variables d'environnement
  cli.js                npm run token / token:rotate
  lib/                  auth, vault (chiffrement), ssh (pool + TOFU), terminal, sftp, git,
                        monitor, proxy, push, journal, validate, shell (échappement), claude (sessions tmux),
                        access (contrôle d'accès + seconde barrière), agents, agent-install,
                        diff + compare (comparer), castsearch + recorder (replays), copy (copie d'hôte à hôte)…
  db/                   SQLite : couche d'accès unique (index.js), migrations (schema.js), import des anciens JSON
  routes/               Routes REST par module
public/                 PWA (vanilla JS, modules ES, sans build)
  index.html, sw.js, manifest.webmanifest, icons/
  sw-actions.js, sw-share.js   logique pure du service worker (boutons des notifications, Partager vers Corvus), testée à part
  css/tokens.css        Source unique des valeurs de thème
  js/ui/                Composants partagés (boutons, champs, dialogues, graphiques…)
  js/views/             Une vue par module
deploy/                 install-linux.sh (install-pi.sh = alias), corvus.service (systemd),
                        windows/install-windows.ps1 et start-corvus.ps1, demo/fake-ransomware.sh
agent/                  Agent Rust (cargo build / cargo test) ; deploy/agent/ : service et drop-ins systemd
scripts/                check-pure-js.js, render-icons.js, make-logo.mjs, captures.mjs
docs/                   securite.md, notifications.md, plan.md, protocole-agent.md, suite-pi.md, img/
test/                   unit, e2e, ui + sshd de test
.github/workflows/      ci.yml (tests, OpenSSH réel, agent, Docker), release.yml (release + image ghcr.io)
CHANGELOG.md, Dockerfile, docker-compose.yml
```

## Points de conception

- **Un seul contrôle d'accès** (`server/lib/access.js`) pour toutes les routes d'hôte : une nouvelle route est protégée d'office.
- **Une seule couche d'accès à la base** (`server/db/index.js`) et des migrations versionnées.
- **Coffre** : une clé de données chiffrée par une clé dérivée de la passphrase (ou du token d'amorçage).
- **Gros contenus** : compressés (brotli), chiffrés, dédupliqués par empreinte (`<stockage>/blobs/`).
- **Le logo** est généré par `scripts/make-logo.mjs` avec une graine fixe (`node scripts/make-logo.mjs && npm run icons`).
- **Les captures** de la documentation sont générées par `scripts/captures.mjs` à partir d'une instance de démonstration.

## Documents du dépôt

| Fichier | Contenu |
|---|---|
| `docs/securite.md` | Modèle de menaces et mesures |
| `docs/notifications.md` | Notifications push |
| `docs/protocole-agent.md` | Protocole de l'agent |
| `docs/plan.md` | Décisions et plan |
| `docs/suite-pi.md` | Validations en conditions réelles, reste à faire |
| `CHANGELOG.md` | Historique des versions |
