# Comptes, rôles et jetons d'API

## Premier administrateur

Au premier lancement, un **token d'amorçage** (`cv_…`) s'affiche. Il sert uniquement à créer le premier administrateur ; ensuite il ne
permet plus de se connecter (il reste la clé du coffre si aucune passphrase maître n'est définie). Voir [Démarrage rapide](Demarrage-rapide).

## Connexion

- **Identifiant + mot de passe** (12 caractères minimum, haché avec scrypt) + **TOTP obligatoire** (code à 6 chiffres, 30 s). Un code ne
  sert qu'une fois.
- **Passkeys** (WebAuthn, facultatif) : connexion sans mot de passe, avec vérification de l'utilisateur sur l'appareil (empreinte,
  visage ou code). Elles exigent HTTPS sur un nom de domaine (`https://<machine>.<tailnet>.ts.net`) ou `localhost`.
- Session : cookie `HttpOnly; SameSite=Strict`, 30 jours (`SESSION_TTL_DAYS`). Désactiver un compte coupe ses sessions.
- Après 10 échecs, blocage de 15 minutes (par IP **et** par identifiant), avec un délai croissant entre les essais.

## Rôles

| Rôle | Peut |
|---|---|
| **Administrateur** | Tout : comptes, hôtes, agents, réglages ; la restauration de fichiers (Rembobiner) exige d'être administrateur de l'hôte |
| **Opérateur** | Utiliser les hôtes qui lui sont accordés (terminal, fichiers, git, supervision…), lire les journaux système, le pare-feu et les comptes de l'hôte, acquitter les alertes, copier des fichiers entre hôtes |
| **Lecture seule** | Consulter (hôtes, fichiers lisibles par le compte SSH, supervision, services, mises à jour, enregistrements de **ses** sessions), sans agir ni lire les journaux système, le pare-feu, les comptes de l'hôte ou l'historique des fichiers |

**Depuis la 1.1** : geler, dégeler ou arrêter un processus par l'agent, l'isolement réseau, la restauration de fichiers et toute action de la section *Admin* qui modifie exigent d'être **administrateur de l'hôte**.

Les droits se donnent **par hôte, par groupe, ou « tous les hôtes »**. Un droit ne dépasse jamais le rôle du compte. Un hôte non
accordé est **invisible** (réponse 404). Un seul contrôle d'accès (`server/lib/access.js`) décide pour toutes les routes : toute
nouvelle route d'hôte est protégée d'office.

## Playbooks (1.3)

| | lecteur | opérateur | administrateur |
|---|---|---|---|
| Historique et sorties des [playbooks](Playbooks) | des hôtes qu'il voit | idem | tout |
| Lire et **lancer** un playbook | non | si **tous** ses hôtes cibles lui sont accordés au niveau opérateur (sinon 404) | tout |
| **Arrêt d'urgence**, annuler son lancement | non | oui | oui (tout lancement) |
| Créer / modifier / supprimer, secrets, planifications, déclencheurs, webhooks, interrupteur général | non | non | oui |

Un droit « lecteur » sur un hôte ne suffit pas à lancer un playbook qui le vise, même pour un compte opérateur.

## Créer un compte

*Réglages → Utilisateurs* : identifiant, rôle, hôtes ou groupes accordés. Corvus génère un **mot de passe provisoire**, à changer à la
première connexion ; le TOTP est enrôlé à ce moment-là (lien `otpauth://` ou saisie manuelle de la clé : il n'y a pas de QR code).
Le dernier administrateur est protégé : il ne peut être ni supprimé, ni rétrogradé.

## Jetons d'API

Des jetons personnels (`cvu_…`) permettent de scripter l'API avec `Authorization: Bearer` ([API](API)). Ils sont révocables, stockés hachés, et
valent **pour l'API seulement** (pas pour ouvrir une session dans l'interface). **Depuis la 1.1, un jeton ne peut ni créer de jeton, ni enregistrer
de passkey, ni changer de mot de passe, ni gérer les comptes** : ces actions exigent une session de navigateur (`403 SESSION_REQUIRED`). Un jeton **n'expire pas** :
révoquez-le dès qu'il a servi.

```bash
curl -H "Authorization: Bearer $CORVUS_API_TOKEN" https://<machine>.<tailnet>.ts.net/api/hosts
```

Ne mettez jamais un jeton dans un fichier versionné ; utilisez une variable d'environnement, et **révoquez-le** quand il a servi.

## Perdu son TOTP ?

Un administrateur peut réinitialiser le TOTP d'un compte. Si c'est l'**administrateur unique** : arrêtez Corvus, puis

```bash
sqlite3 <stockage>/corvus.db "UPDATE users SET totp_enabled=0 WHERE username='admin'"
```

L'enrôlement sera redemandé à la connexion suivante (le mot de passe reste exigé).

## Journal

Chaque action sensible est journalisée avec le compte, l'IP et l'hôte, dans un journal chaîné par SHA-256 : voir [Sécurité](Securite).
