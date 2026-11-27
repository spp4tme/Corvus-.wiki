# Démarrage rapide

Le chemin le plus court pour essayer Corvus sur une machine quelconque.

## Prérequis

**Node.js 22.13 ou plus** (24 LTS recommandé), voir <https://nodejs.org>. Aucune compilation native : les dépendances du
serveur sont 100 % JavaScript (`npm run check:pure` le vérifie).

## Lancer

```bash
git clone https://github.com/spp4tme/Corvus-.git corvus && cd corvus
npm ci            # ou npm install
npm start
```

Au premier lancement, le **token d'accès** s'affiche dans la console :

```
================================================================
  PREMIER LANCEMENT — token d'accès Corvus (à coller dans l'app) :

  cv_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
================================================================
```

## Premier compte

1. Ouvrez <http://127.0.0.1:7680> et collez le token.
2. **Créez le compte administrateur** : identifiant, mot de passe (12 caractères minimum), puis double authentification **TOTP**
   dans votre application d'authentification (Aegis, Google Authenticator, 1Password…).
3. Ajoutez un hôte : adresse IP `100.x.y.z` ou `machine.tailnet.ts.net`, utilisateur, mot de passe ou clé privée.
4. Cliquez sur **Tester la connexion**, puis ouvrez le terminal.

Le token ne sert plus qu'à cette première étape. Pour le réafficher : `npm run token`.

Autres comptes : *Réglages → Utilisateurs* (rôle, hôtes ou groupes accordés, mot de passe provisoire à changer à la première
connexion, TOTP enrôlé à ce moment-là). Voir [Comptes et rôles](Comptes-et-roles).

> **Chaque installation génère son propre token** et garde ses secrets dans son dossier `data/` (ignoré par git) : le dépôt ne
> contient aucune clé, aucun token ni aucun identifiant.

## Et ensuite ?

- Pour l'utiliser depuis le téléphone, exposez Corvus sur votre tailnet : [Tailscale et PWA](Tailscale-et-PWA).
- Pour un service permanent : [Installation sur Linux](Installation-Linux) ou [Docker](Installation-Docker).
- Pour la défense : [L'agent](Agent-vue-d-ensemble).

## Le plus court chemin, selon votre besoin

| Vous voulez… | Commande |
|---|---|
| **Essayer en 1 minute** (Node.js 22.13+) | `git clone https://github.com/spp4tme/Corvus-.git corvus && cd corvus && npm ci && npm start` |
| **Un service permanent** sur Linux / Raspberry Pi | Télécharger l'archive de la [dernière release](https://github.com/spp4tme/Corvus-/releases/latest), puis `tar xzf corvus-*.tar.gz && cd corvus-* && sudo ./deploy/install-linux.sh` |
| **Docker** (amd64 et arm64) | `docker run -d --name corvus --network host -v corvus-data:/data ghcr.io/spp4tme/corvus:latest` |
| **L'agent** sur un hôte à protéger | L'écran *Agents* de Corvus affiche une commande à coller : [Installation de l'agent](Agent-installation) |
