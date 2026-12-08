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
- Rôles : administrateur, opérateur, lecture seule ; droits par hôte, par groupe ou « tous » ; un hôte non accordé est **invisible** (404).
- **Deux barrières** : un contrôle central (`access.js`) **et** une seconde barrière dans chaque routeur, qui revérifie le droit sur l'hôte : une route
  oubliée ou une variante de chemin (casse, `/` final, `%61`) ne contourne rien.
- **Un « lecteur » ne lit ni les journaux système, ni le pare-feu, ni les comptes de l'hôte, ni l'historique des fichiers** (réservés aux opérateurs depuis la 1.1) ;
  geler ou arrêter un processus par l'agent (root) est réservé à l'**administrateur de l'hôte**.
- Cookie `HttpOnly; SameSite=Strict` (+ `Secure` en HTTPS), 30 jours. Jetons d'API `cvu_…` personnels, révocables, stockés hachés. **Un jeton ne peut ni créer de jeton, ni enregistrer de passkey, ni créer de compte** (il
  faut une session de navigateur) : un jeton volé ne peut pas se perpétuer. Les jetons **n'expirent pas** : révoquez-les.
- Limitation des échecs par IP **et** par identifiant : délai exponentiel (0,25 s → 8 s), blocage 15 minutes après 10 échecs, réponse en
  temps constant que le compte existe ou non.
- **Passkeys** (option) : vérification de l'utilisateur exigée, défi à usage unique (5 min), origine et domaine vérifiés, compteur
  anti-clonage.

Détails : [Comptes et rôles](Comptes-et-roles).

## Journal d'audit à chaînage cryptographique

Connexions (réussies et échouées), terminaux, transferts SFTP, git, Docker, processus, comptes, hôtes, sauvegardes : chaque entrée indique
le compte, l'IP et l'hôte. Chaque entrée contient l'empreinte SHA-256 de la précédente : *Journal → Vérifier l'intégrité* recalcule toute
la chaîne et signale la première entrée modifiée ou supprimée. Le journal n'est **jamais purgé**. On ne dit pas « infalsifiable » : toute modification est **détectable**, pas impossible.

**Limite** : un attaquant root sur le serveur Corvus peut recalculer toute la chaîne. **Notez l'empreinte de tête ailleurs que sur le serveur** :
`sudo corvus journal-head` (ou `node server/cli.js journal-head`) affiche l'empreinte, le nombre d'entrées et l'état de la chaîne (code de sortie 2
si elle est rompue). Comparez-la de temps en temps.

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
- **Définissez une passphrase maître** : sans elle, voler le dossier de données donne accès aux secrets. Corvus vous le dit : **avertissement bloquant à
  l'installation** (le script `install-linux.sh` demande de définir la passphrase ou de taper « je comprends » ; sans terminal, la première
  installation s'arrête sauf `--accept-no-passphrase`), **bandeau permanent** pour les administrateurs et alerte dans *Réglages → Stockage*.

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

Depuis la 1.4.2 ([Notifications](Notifications#que-recevoir--142)) : un compte ne reçoit **que ce que le journal lui montrerait**, et ces
droits sont **revérifiés au moment de la livraison** (audit 1.4.2 : un accès retiré pendant qu'une notification attendait dans la file d'un
appareil ne la laisse plus passer). Chaque appareil a sa file (bornée : 50 notifications, 15 minutes) ; au plus 20 notifications par minute et
par compte. Les alertes **critiques** sont toujours envoyées ; aucun réglage de compte ni d'hôte ne les coupe. Les préférences se règlent
pour **son propre compte** uniquement (clés validées contre le catalogue). Couper les alertes d'un hôte est réservé à l'administrateur de
l'hôte et journalisé.

## L'agent

Authentification mutuelle Ed25519, aucune commande shell, actions nommées validées, droits opt-in, secrets jamais copiés :
[L'agent : vue d'ensemble](Agent-vue-d-ensemble) et [Protocole](Agent-protocole).

## Automatisation (playbooks) (1.3)

Les [playbooks](Playbooks) sont l'endroit le plus dangereux de Corvus : des commandes partent vers vos machines **sans que personne ne regarde**. Les règles :

- **Désactivée par défaut.** L'**interrupteur général** `automation.enabled` est faux à l'installation. Tant qu'un administrateur ne l'a pas activé (écran *Playbooks*, avec confirmation), **rien ne se lance** : ni à la main,
  ni sur planning, alerte ou webhook, et les échéances passées pendant l'arrêt ne sont **jamais rejouées**. Chaque changement est journalisé ; l'éteindre **interrompt** ce qui tourne, et l'**arrêt d'urgence** (ouvert aux opérateurs :
  il n'exécute rien) fait de même. *Pourquoi le défaut est « éteint » : une mise à jour ne doit jamais donner à votre installation un pouvoir qu'elle n'avait pas.*
- **Sur l'hôte, par SSH, jamais dans Corvus** : aucune exécution de code dans le processus du serveur. Les hôtes Windows et « agent seul » sont refusés **à chaque exécution**.
- **Injection** : paramètres toujours entre quotes POSIX, modèles refusés s'ils les placent entre quotes, dans un backtick, un commentaire ou un heredoc ; secrets transmis sur l'entrée standard (jamais dans `ps`), masqués partout.
- **Un secret ne part jamais où l'opérateur le décide** (audit 1.3, gravité haute) : une commande qui utilise un secret n'accepte aucun paramètre libre (`string`, `path`, `host`).
- **Bornes** : étapes, durées, sortie, concurrence (par hôte, globale, un seul lancement par playbook), fréquence (plafond **strict** du limiteur de débit sur le lancement, 5 minutes minimum entre deux déclenchements planifiés, coupe-circuit des alertes).
- **Droits** : l'administrateur administre ; l'opérateur ne lance que ce dont **tous** les hôtes lui sont accordés (sinon 404) ; un playbook n'élève jamais les droits. Un lancement automatique exige `autoAutorise` et n'est jamais « danger ».
- **Webhook entrant public** : jeton limité à un playbook, HMAC, horodatage, anti-rejeu, limites par IP et par jeton, refus uniformes. **Webhook sortant** : cible d'administrateur, pas de redirection, adresses lien-local refusées, jamais de sortie.
- **Journal** : qui / quoi / où / résultat pour chaque exécution, **jamais** de sortie ni de valeur de secret.

Rapport complet (trouvé, corrigé, vérifié, non testé) : [`docs/audit-1.3.0.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/audit-1.3.0.md).

## Audit de posture et mises à jour (1.4)

Détail et limites : [Audit de posture](Audit-de-posture), [Mises à jour des hôtes](Mises-a-jour-des-hotes).

- **Lecture seule, par construction.** Un contrôle est une liste d'arguments (jamais un texte shell), entourée de quotes par Corvus et validée contre une **liste blanche fermée** au chargement ET à chaque exécution. Les empreintes de mots de passe ne quittent jamais l'hôte ; rien de brut n'est conservé.
- **Droits** : lecteur = lire ; opérateur = auditer, analyser et appliquer des mises à jour (un groupe n'est traité que si **tous** ses hôtes lui sont accordés, sinon 404 et rien ne part) ; administrateur = profil, exceptions justifiées, corrections guidées et fenêtre de maintenance. Hôte non accordé = 404.
- **Jamais de mot de passe sudo** : seul `sudo -n` est utilisé ; sans lui, les contrôles concernés sont « non vérifiables » (et non en échec).
- **Corrections** : confirmation renforcée (nom de l'hôte retapé), filet de retour arrière posé **sur l'hôte** avant tout changement qui peut couper l'accès, vérification par une **nouvelle connexion** ; jamais automatiques. Audit 1.4 (gravité haute) : les playbooks de correction étaient lançables par la route générique des playbooks, sans ces garde-fous ; ils sont désormais **réservés**. **1.4.4 (gravité moyenne)** : le filet posait sa sauvegarde, son script de minuterie et son PID dans `/var/tmp`, sous un nom prévisible dont l'identifiant se lit dans `ps`. Un **compte local hostile sur l'hôte cible** pouvait créer ces fichiers (ou des liens) avant root, et faire **exécuter en root un script qu'il possède**, écraser un fichier arbitraire, ou faire tuer un processus. L'exploitation **exige ce compte local** ; les protections du noyau (`fs.protected_regular`, `fs.protected_symlinks`) en couvrent une partie selon la distribution, pas tous les cas (Alpine, noyaux sans systemd). Corrigé : dossier **privé** créé par root, étapes qui échouent fermées, script contrôlé avant lancement, désarmement qui ne tue que ce qu'il a lancé (voir [Audit de posture](Audit-de-posture)). *Essayé avec un hôte simulé et la CI Linux, pas sur un vrai hôte avec un vrai `sshd`.*
- **Mises à jour** : listes fermées de commandes, un verrou par hôte, annulation seulement entre deux transactions, jamais de redémarrage automatique, verrous dpkg/rpm expliqués et jamais forcés.
- **Rapports** : page HTML autonome (aucun script, aucune ressource externe, CSP stricte), contenu d'hôte échappé, aucun secret, aucune adresse.
- **Limiteur de débit** : audit et application de mises à jour passent par le plafond **strict**.

Rapport complet (trouvé, corrigé, vérifié, non testé) : [`docs/audit-1.4.0.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/audit-1.4.0.md).

## Hôte « agent seul » (1.2.5)

- Aucune connexion SSH n'est construite pour un tel hôte : la garde est dans `connectConfig` (point de passage unique), donc test, terminal, SFTP, supervision, Git, Docker et copie répondent `409 AGENT_ONLY`.
  Vérifié par un faux « port SSH » qui compte les connexions : zéro.
- **Aucun secret** accepté ni stocké pour cette méthode. Passer un hôte existant en « agent seul » **efface** ses secrets : irréversible, donc `confirm: true` côté serveur et confirmation dans l'interface.
- Création et changement de méthode réservés à l'**administrateur** ; un opérateur ou un lecteur est refusé, quelle que soit la casse ou le « / » final.
- La sonde de disponibilité ignore ces hôtes (pas d'adresse à sonder, jamais de fausse alerte « injoignable »).

## Agent Windows et macOS (1.2)

- **Le serveur ne se fie pas à la plateforme annoncée** : elle sert à l'affichage ; aucun droit n'en dépend, et les capacités qui n'existent pas hors Linux sont refusées côté serveur (`409`).
- **Identité** : ACL Windows sans héritage (SYSTEM, Administrateurs, propriétaire ; le compte du service est ajouté en lecture seule par `install.ps1`), 0600 sous macOS ; le fichier est protégé **avant** d'y écrire la clé privée (fenêtre corrigée en 1.2, gravité faible).
- **Installation** : SHA-256 vérifié avant toute exécution ; dossier d'installation refusé s'il est modifiable par un non-administrateur (Windows) ; dossier de root et non `/usr/local/bin` (macOS).
- **Chemins** : les dossiers surveillés refusent UNC, `\\?\`, flux `:`, noms réservés (`CON`, `NUL`…), points finals, `..`.
- *Vérifié* (2026-11-28, un PC Windows 11) : le compte virtuel `NT SERVICE\CorvusAgent` lit `identity.json` ; l'ACL nomme aussi le compte de l'administrateur qui a enrôlé l'agent.
- *Non vérifié* : tout sur un Mac réel. Voir [Limites connues](Limites-connues).

## Nouveautés 1.1 : surface d'attaque

| Fonction | Contrôles |
|---|---|
| [Comparer](Comparer) | lecteur sur chaque hôte (404 avant toute lecture), valeurs sensibles masquées côté serveur, révélation journalisée |
| [Recherche dans les replays](Enregistrements-et-partage) | mêmes droits que la relecture, sans index (rien en clair sur disque), requête jamais journalisée |
| [Boutons des notifications](Notifications) | push sans contenu ; boutons calculés par compte ; « Isoler… » ouvre la confirmation, n'isole jamais |
| [Copie d'hôte à hôte](Copie-d-hote-a-hote) | droits des deux hôtes, pas d'écrasement sans confirmation, liens non suivis, atomique, bornes |
| [Partager vers Corvus](Partager-vers-Corvus) | rien d'envoyé sans choix, stockage propre au compte, dépôts d'autres sites refusés |

## Audits

- [`docs/audit-1.1.0.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/audit-1.1.0.md) : ce qui a été trouvé, corrigé, **et ce qui reste ouvert ou n'a pas pu être vérifié**.
- [`docs/modele-de-menace.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/modele-de-menace.md) : actifs, adversaires, ce que Corvus protège et ne protège pas.
- [`SECURITY.md`](https://github.com/spp4tme/Corvus-/blob/main/SECURITY.md) : signaler une vulnérabilité (privé, via GitHub Security Advisories), versions prises en charge, périmètre.
- Chaîne de livraison : actions GitHub épinglées par empreinte de commit, `npm audit` et `cargo audit` en CI, CodeQL, OpenSSF Scorecard, Dependabot.

## Que faire si…

| Situation | Action |
|---|---|
| **Token compromis** | `npm run token:rotate` (ou `sudo corvus rotate-token`), puis redémarrez Corvus |
| **Appareil perdu** | Un administrateur désactive le compte ou réinitialise son TOTP (coupe ses sessions) ; retirez l'appareil du tailnet |
| **Administrateur unique qui perd son TOTP** | Voir [Comptes et rôles](Comptes-et-roles#perdu-son-totp-) |
| **Alerte host key** | Ne vous connectez pas tant que vous n'avez pas vérifié l'empreinte |
| **Jeton d'API exposé** | Révoquez-le dans *Réglages → Mon compte → Jetons d'API* |
| **Soupçon de ransomware** | [Anti-ransomware](Anti-ransomware), [Isolement](Isolement-reseau), puis [Rembobiner](Rembobiner) |

## Signaler une faille

**En privé** : [Security → Report a vulnerability](https://github.com/spp4tme/Corvus-/security/advisories/new) (GitHub Security Advisories). Ne publiez pas d'exploit ; voir [`SECURITY.md`](https://github.com/spp4tme/Corvus-/blob/main/SECURITY.md).

## Ce qui n'est pas couvert

Corvus ne protège pas contre un attaquant déjà **root sur le serveur Corvus**, ni contre un appareil du tailnet compromis dont le
propriétaire a un compte Corvus valide avec TOTP. La confidentialité sur le réseau vient de Tailscale.
