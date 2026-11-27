# Releases et paquets

Chaque version est publiée sur la page [Releases](https://github.com/spp4tme/Corvus-/releases) du dépôt par le workflow
[`release.yml`](https://github.com/spp4tme/Corvus-/blob/main/.github/workflows/release.yml), **sans aucun secret à configurer** (il utilise
le `GITHUB_TOKEN` du dépôt).

| Élément | Où |
|---|---|
| `corvus-<version>.tar.gz` : Corvus (serveur, interface, scripts d'installation, documentation) | Release |
| `corvus-agent-<version>-linux-x86_64` et `-aarch64` : agent, binaires statiques | Release |
| `SHA256SUMS` : `sha256sum -c SHA256SUMS --ignore-missing` | Release |
| Image Docker `ghcr.io/spp4tme/corvus:<version>` et `:latest` (amd64 et arm64) | [Packages](https://github.com/spp4tme/Corvus-/pkgs/container/corvus) |

## Vérifier un téléchargement

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

Le script d'installation de l'agent le fait pour vous.

## Publier une version (pour le mainteneur)

```bash
# 1. Mettre à jour CHANGELOG.md (section « ## [X.Y.Z] - date »), package.json et agent/Cargo.toml (même numéro)
#    (et agent/Cargo.lock, package-lock.json)
# 2. Commit, attendre la CI verte, puis l'étiquette : le workflow vérifie que les trois numéros concordent
git tag vX.Y.Z && git push origin main vX.Y.Z
```

Le workflow :

1. **vérifie** que `package.json`, `agent/Cargo.toml` et le CHANGELOG concordent ;
2. **compile l'agent** pour x86_64 et aarch64 ;
3. **crée la release** avec les notes extraites du CHANGELOG, l'archive, les binaires et `SHA256SUMS` ;
4. **publie l'image Docker** multi-architecture.

Un numéro qui ne concorde pas, ou une section absente du CHANGELOG, fait échouer la publication **avant tout envoi**.

> Pour que `docker pull` fonctionne, la page *Packages* doit être en visibilité **Public** (voir [Installation Docker](Installation-Docker)).

## Numérotation

[SemVer](https://semver.org/lang/fr/). Le protocole de l'agent et les données restent compatibles entre les versions 0.2.x, 1.0.x et 1.1.x.

## Historique résumé

| Version | Contenu |
|---|---|
| **1.1.0** | Comparer, recherche et export des replays, boutons des notifications, copie d'hôte à hôte, Partager vers Corvus ; audit de sécurité (jetons d'API, lectures sensibles, passphrase maître, SQLite de l'agent) |
| **1.0.2** | Messages de l'interface renvoyant au wiki |
| **1.0.1** | Correctif du contrôle de rôle (casse, `/` final) |
| **1.0.0** | Installation de l'agent en une commande, fanotify |
| **0.2.1** | Nouveau logo ; durcissements Rembobiner, enregistrements, productivité |
| **0.2.0** | Multi-comptes, agent, Rembobiner, Prévisualiser, Radiographie, anti-ransomware, SQLite |
| **0.1.0** | Première version : hôtes SSH, terminal, fichiers, git, supervision, PWA |

Détails : [CHANGELOG](https://github.com/spp4tme/Corvus-/blob/main/CHANGELOG.md).
