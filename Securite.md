# Sécurité

Corvus donne un **shell sur vos machines** à ses utilisateurs. Il est conçu pour n'être joignable **que depuis votre tailnet Tailscale**.
Cette page résume le modèle ; la version détaillée est [`docs/securite.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/securite.md) dans le dépôt.

## Règles d'exposition

| ✅ À faire | ❌ À ne jamais faire |
|---|---|
| `BIND=127.0.0.1` (défaut) + `tailscale serve --https=443 http://127.0.0.1:7680` | `tailscale funnel` (publie sur Internet) |
| ou `BIND=100.x.y.z` (IP Tailscale de la machine) | redirection de port sur la box, `BIND=<IP publique>` |
| HTTPS via `tailscale serve` (certificat `*.ts.net` automatique) | reverse-proxy public (nginx, Cloudflare Tunnel…) |

Corvus **refuse de démarrer** si `BIND` est une adresse IP publique (contournable seulement avec `CORVUS_ALLOW_PUBLIC_BIND=1`, à ne pas
utiliser). `0.0.0.0` et les adresses LAN déclenchent un avertissement. Vous pouvez aussi restreindre l'accès avec les **ACL Tailscale**.

## Couches de défense

```mermaid
flowchart TD
    R["Réseau : tailnet Tailscale (WireGuard)"] --> E["Exposition : 127.0.0.1 + tailscale serve, HTTPS"]
    E --> A["Authentification : mot de passe + TOTP (ou passkey)"]
    A --> D["Droits : rôle + hôtes accordés (un seul contrôle)"]
    D --> J["Journal chaîné SHA-256"]
    D --> S["Secrets chiffrés au repos"]
```

## Comptes et authentification

- Comptes nominatifs : mot de passe (12 caractères minimum, haché **scrypt**) + **TOTP obligatoire** (anti-rejeu).
- Le token d'amorçage ne sert qu'à créer le premier administrateur.
- Rôles : administrateur, opérateur, lecture seule ; droits par hôte, par groupe ou « tous » ; un hôte non accordé est **invisible**.
- Cookie `HttpOnly; SameSite=Strict` (+ `Secure` en HTTPS), 30 jours. Jetons d'API `cvu_…` personnels, révocables, stockés hachés.
- Limitation des échecs par IP **et** par identifiant : délai exponentiel (0,25 s → 8 s), blocage 15 minutes après 10 échecs, réponse en
  temps constant que le compte existe ou non.
- **Passkeys** (option) : vérification de l'utilisateur exigée, défi à usage unique (5 min), origine et domaine vérifiés, compteur
  anti-clonage.

Détails : [Comptes et rôles](Comptes-et-roles).

## Journal d'audit infalsifiable

Connexions (réussies et échouées), terminaux, transferts SFTP, git, Docker, processus, comptes, hôtes, sauvegardes : chaque entrée indique
le compte, l'IP et l'hôte. Chaque entrée contient l'empreinte SHA-256 de la précédente : *Journal → Vérifier l'intégrité* recalcule toute
la chaîne et signale la première entrée modifiée ou supprimée. Le journal n'est **jamais purgé**.

**Limite** : un attaquant root sur le serveur Corvus peut recalculer toute la chaîne. Notez l'empreinte de tête affichée (ou exportez-la)
pour comparer plus tard.

## API et navigateur

- Toutes les routes `/api/*` (sauf `health`, `auth/*` et l'enrôlement des agents) et `/ws/*` exigent un compte authentifié.
- **Anti-CSRF** : toute mutation par cookie exige l'en-tête `X-Corvus: 1` et une origine identique.
- **Origin check** sur les WebSocket pour les navigateurs.
- En-têtes : CSP stricte (`script-src 'self'`, `object-src 'none'`, `base-uri 'none'`, `frame-ancestors 'self'`), `nosniff`,
  `Referrer-Policy: no-referrer`, COOP, HSTS. `style-src` autorise `'unsafe-inline'` (requis par xterm.js) ; les scripts restent stricts.
- Le frontend n'utilise **jamais `innerHTML`** avec des données distantes : tout passe par `textContent`.

## Secrets

- Mots de passe, clés privées et passphrases : **AES-256-GCM**, clé de données elle-même chiffrée par une clé dérivée (**scrypt**) de
  `CORVUS_MASTER_PASSPHRASE` si définie, sinon du token d'amorçage. Fichiers en 600, dossier en 700.
- Les secrets ne sont **jamais renvoyés** au navigateur (seulement `hasPassword` / `hasKey`).
- **Définissez une passphrase maître** : sans elle, voler le dossier de données donne accès aux secrets.

## SSH

- **Host keys en TOFU** : l'empreinte SHA-256 est mémorisée à la première connexion ; si elle change, la connexion est **refusée** avec
  les deux empreintes affichées. Vérifiez hors bande (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` sur la machine) avant
  d'accepter. La toute première connexion fait confiance à la clé présentée : comparez l'empreinte affichée par « Tester ».
- Toute commande construite côté serveur échappe ses arguments (quotes POSIX) après validation stricte (chemins, identifiants, SHA, noms de
  branche, noms de conteneur, PID, signaux en liste blanche). Messages de commit par stdin ; fichiers par SFTP (aucun shell).
- Les fichiers distants téléchargés ou prévisualisés sont servis sous `CSP: sandbox`.

## Proxy web

Cibles limitées aux adresses Tailscale et loopback, vérifiées **après** résolution DNS (anti DNS-rebinding) ; le chemin ne peut jamais
changer d'hôte ; accès par jeton aléatoire (expiration glissante de 12 h) ; le cookie Corvus n'est jamais transmis ; pages servies dans un
bac à sable sans `allow-same-origin`.

## Notifications push

VAPID (ES256), push **sans contenu** (le détail est récupéré avec la session), limité à une notification de terminal toutes les 3 s par
session, seuls les services de push des navigateurs sont contactés.

## L'agent

Authentification mutuelle Ed25519, aucune commande shell, actions nommées validées, droits opt-in, secrets jamais copiés :
[L'agent : vue d'ensemble](Agent-vue-d-ensemble) et [Protocole](Agent-protocole).

## Que faire si…

| Situation | Action |
|---|---|
| **Token compromis** | `npm run token:rotate` (ou `sudo corvus rotate-token`), puis redémarrez Corvus |
| **Appareil perdu** | Un administrateur désactive le compte ou réinitialise son TOTP (coupe ses sessions) ; retirez l'appareil du tailnet |
| **Administrateur unique qui perd son TOTP** | Voir [Comptes et rôles](Comptes-et-roles#perdu-son-totp-) |
| **Alerte host key** | Ne vous connectez pas tant que vous n'avez pas vérifié l'empreinte |
| **Jeton d'API exposé** | Révoquez-le dans Corvus |
| **Soupçon de ransomware** | [Anti-ransomware](Anti-ransomware), [Isolement](Isolement-reseau), puis [Rembobiner](Rembobiner) |

## Signaler une faille

Ouvrez une issue sur le dépôt sans détail exploitable, ou contactez le mainteneur par GitHub. Ne publiez pas d'exploit.

## Ce qui n'est pas couvert

Corvus ne protège pas contre un attaquant déjà **root sur le serveur Corvus**, ni contre un appareil du tailnet compromis dont le
propriétaire a un compte Corvus valide avec TOTP. La confidentialité sur le réseau vient de Tailscale.
