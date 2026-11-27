# Contribuer

Corvus est un projet indépendant, sous licence **MIT**. Les contributions sont bienvenues : signalements, essais sur du matériel varié,
documentation, correctifs.

## Les règles du projet

1. **Une étape = un commit + des tests + la documentation à jour**, et la liste de ce qui n'a pas pu être testé.
2. **Zéro IA dans l'application** : règles et statistiques seulement.
3. **Dépendances du serveur 100 % JavaScript** : `npm run check:pure` doit passer (pas de binaire natif).
4. **Toute action destructive demande une confirmation explicite** et laisse une trace dans le journal.
5. **Gratuit, auto-hébergé, sans cloud, sans télémétrie.**
6. **Honnêteté** : ce qui n'a pas été éprouvé est écrit comme tel ([Limites connues](Limites-connues)).
7. Rust : code simple, commentaires en français.

## Mettre en place l'environnement

```bash
git clone https://github.com/spp4tme/Corvus-.git corvus && cd corvus
npm ci
npm test                       # ~2 minutes
(cd agent && cargo test)       # tests de l'agent (Rust)
```

Pour l'interface : un navigateur Chrome, Edge ou Chromium est nécessaire (`npm run test:ui`). Voir [Tests et CI](Tests-et-CI).

## Proposer un changement

1. Créez une branche ou un fork.
2. Écrivez le changement **et son test**.
3. Lancez `npm test`, `npm run check:pure` et, si vous touchez l'agent, `cd agent && cargo test`.
4. Mettez à jour la documentation : README, ce wiki, `CHANGELOG.md` si le changement est visible.
5. Ouvrez une *pull request* qui explique **pourquoi**, et qui liste ce que vous n'avez pas pu tester.

## Régénérer les captures

```bash
(cd agent && cargo build --release) && node scripts/captures.mjs
```

Un navigateur Chrome, Edge ou Chromium est requis. Les captures viennent d'une instance de démonstration : aucune donnée réelle.

## Régénérer le logo

```bash
node scripts/make-logo.mjs && npm run icons
```

## Publier une version

[Releases et paquets](Releases-et-paquets).

## Signaler un problème

Une issue sur <https://github.com/spp4tme/Corvus-/issues> : version de Corvus, système, journaux (sans secret), comportement attendu.
Pour une faille de sécurité, ne publiez **aucun** détail exploitable : voir [Sécurité](Securite).

## Où trouver quoi

[Architecture](Architecture) décrit la structure du dépôt. Le journal des essais réels est
[`docs/suite-pi.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/suite-pi.md).
