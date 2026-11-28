# Tests et intégration continue

## Lancer les tests

```bash
npm test          # tout : unitaires + bout en bout + comptes + passkeys + productivité + interface
npm run test:e2e  # bout en bout uniquement
npm run test:ui   # interface (Edge ou Chrome requis ; ignoré sinon)
npm run check:pure
```

`npm test` utilise une liste explicite de fichiers, compatible Node 22.13 et plus. Pour l'agent : `cd agent && cargo test`.

Le test d'intégration de l'agent lance un vrai binaire : s'il est périmé, pointez-le avec
`CORVUS_AGENT_BIN=/chemin/vers/agent/target/release/corvus-agent npm test`.

## Ce que couvrent les tests

- **Bout en bout** (`test/e2e.test.js`) : un vrai serveur Corvus (HTTP + WebSocket) face à un **sshd de test en pur JS**
  (`test/helpers/fake-sshd.js`, basé sur `ssh2.Server`). Ce sshd exécute les commandes via bash, sert le SFTP sur un dossier temporaire
  et fournit un faux `docker`. Couverture : auth, CSRF, hôtes, secrets, TOFU, terminal et reprise, SFTP, git (dont tentatives
  d'injection), supervision, processus, Docker, proxy, push, Claude Code (faux `tmux` et faux `claude`).
- **Unitaires** (`test/unit.test.js`) : parseurs sur de **vraies sorties Linux** (Raspberry Pi : `/proc`, `df`, `ps`), `git status -z`,
  échappement shell vérifié dans un vrai `sh`, validateurs, coffre chiffré, classification d'adresses, régressions d'audit.
- **Comptes, passkeys, productivité** : rôles, droits par hôte, TOTP, WebAuthn, snippets, routines, annulation.
- **Agent** (`test/agent.test.js` et tests Rust) : enrôlement, authentification mutuelle, tampon sans doublon, rembobinage, anti-ransomware,
  radiographie, isolement, installation en une commande.
- **Audit de sécurité** (`test/audit.test.js`, `test/second-barrier.test.js`) : chaque correctif a d'abord eu un test qui échouait ; les routeurs sont aussi montés **sans** le contrôle central pour vérifier la seconde barrière.
- **Nouveautés 1.1** : `compare`, `recordings-search`, `push-actions`, `copy` (deux faux sshd), `share` (service worker isolé dans une machine virtuelle).
- **Interface** (`test/ui.test.js`) : Edge ou Chrome headless via `playwright-core` (aucun navigateur téléchargé), viewport **375 px**
  (mobile) et 1280 px. Vérifie l'absence de débordement horizontal, les cibles tactiles ≥ 44 px et l'absence d'erreurs JavaScript.
  Captures dans `test-results/`.

## Intégration continue

`.github/workflows/ci.yml` s'exécute à chaque push :

| Job | Contenu |
|---|---|
| `node` | `npm test` sur Linux **x86_64** et **ARM64** |
| `real-openssh` | `test/real-ssh.test.js` contre un **vrai OpenSSH** (compte de test créé sur le runner) |
| `agent` | Tests et compilation de l'agent Rust (`cross`, x86_64 et aarch64, cibles musl) |
| `docker` | L'image se construit et répond sur `/api/health` |

| `qualite` | `npm audit --omit=dev --audit-level=high`, `cargo clippy --all-targets -- -D warnings`, `cargo audit` (RustSec) |

En plus : **CodeQL** (analyse statique du JavaScript, chaque push et chaque semaine), **OpenSSF Scorecard** (bonnes pratiques du dépôt), **Dependabot**
(npm, cargo, GitHub Actions, Docker : propositions à relire). **Toutes les actions GitHub sont épinglées par empreinte de commit** (un test l'impose), et chaque
workflow a des permissions minimales.

Les échecs de tests sont remontés en **annotations** (les journaux GitHub exigent une connexion).

Lancer le test OpenSSH réel sur sa machine :

```bash
CORVUS_REAL_SSH=127.0.0.1:22:<utilisateur>:<mot de passe> node --test test/real-ssh.test.js
```

Lancer le test contre un **OpenSSH pour Windows** réel (hôte Windows : détection, SFTP, terminal ConPTY) ; il est ignoré sans cette variable :

```powershell
$env:CORVUS_REAL_WIN_SSH = '127.0.0.1:2222:<utilisateur>:C:/chemin/cle-privee-sans-passphrase'
node --test test/real-openssh-windows.test.js
```

## Validation en conditions réelles

Au-delà des tests automatiques, le projet tient un journal des essais faits sur un **Raspberry Pi réel** (Ubuntu 24.04, Node 24) :
[`docs/suite-pi.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/suite-pi.md). Il liste ce qui a été validé (avec les dates) et ce
qui ne l'a **pas** été : voir [Limites connues](Limites-connues).

## Règles du projet

- Une étape = un commit + des tests + la documentation à jour.
- Zéro IA dans l'application.
- Dépendances du serveur 100 % JavaScript (`npm run check:pure`).
- Toute action destructive demande une confirmation explicite.
