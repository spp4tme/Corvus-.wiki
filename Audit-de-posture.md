# Audit de posture (1.4)

L'écran **Conformité** donne à chaque hôte Linux un **score de 0 à 100** et une liste de contrôles à traiter : SSH, comptes, sudo, pare-feu, services, permissions, mises à jour, horloge, journalisation, noyau. Pour les contrôles en échec, Corvus **propose une correction**, qu'il applique par le moteur des [playbooks](Playbooks), avec une confirmation renforcée et un filet de retour arrière.

> **Inspiré de bonnes pratiques, pas un référentiel.** Les contrôles sont écrits pour Corvus (une trentaine, volontairement). Ils ne reprennent le texte d'aucun benchmark (CIS, STIG…) et **n'attestent la conformité à aucun d'eux**. Un rapport de Corvus ne remplace pas un audit.

## Ce que fait un audit

- **Lecture seule, garantie par construction.** Un contrôle n'est jamais un texte shell : c'est une liste d'arguments (`['stat', '-c', '%a %U %G %n', '/etc/shadow']`) que Corvus met lui-même entre quotes, puis valide contre une **liste blanche fermée** (programme, sous-commande, fichiers, unités). Aucune écriture, aucun `find -exec/-delete`, aucun `sed -i`, aucune redirection. Un contrôle qui contiendrait une autre commande **empêche Corvus de démarrer** ; et la liste est revérifiée à **chaque** exécution.
- **Un seul aller-retour SSH** par hôte (toutes les commandes dans un script, avec des marqueurs aléatoires qu'un fichier de l'hôte ne peut pas falsifier).
- **Les empreintes de mots de passe ne quittent jamais l'hôte.** Pour « comptes sans mot de passe », seul le **nom** des comptes concernés est lu (un `awk` à programme fixe) ; toute empreinte qui apparaîtrait quand même est masquée.
- **Rien de brut n'est conservé** : seuls des verdicts courts (et au plus 25 preuves de 200 caractères) sont enregistrés. Le journal reçoit « qui, quoi, où, résultat », jamais une sortie.
- Un audit à la fois par hôte ; trois en parallèle au plus ; audit de groupe limité à 200 hôtes.

## Les quatre verdicts (et pourquoi ils ne se confondent pas)

| Verdict | Sens | Pénalise le score ? |
|---|---|---|
| **Conforme** | le contrôle a réussi | non (il le fait monter) |
| **Non conforme** | le contrôle a échoué, avec ses preuves | oui, selon la gravité |
| **Non vérifiable** | Corvus n'a pas pu savoir : droits insuffisants (pas de `sudo -n`), outil absent, sortie illisible, délai | **non**, mais compté et montré |
| **Non applicable** | hors profil, ou système non pris en charge | **non**, mais compté et montré |
| **Exception justifiée** | un administrateur a écarté un échec, avec une raison écrite | **non**, mais montré dans chaque rapport |

Un **score élevé** obtenu en ne vérifiant presque rien est trompeur : l'écran affiche donc aussi la **couverture** (part des contrôles applicables réellement mesurés). Si rien n'est mesurable, il n'y a **pas de score** (jamais 100 par défaut).

### Droits d'administration (`sudo -n`)

Certains contrôles lisent des fichiers réservés à root (`/etc/shadow`, `sudoers`, configuration SSH effective, règles du pare-feu). Corvus utilise la détection **`sudo -n`** existante : si elle réussit (ou si le compte est root), il lit ; sinon le contrôle est **non vérifiable** et le dit. Corvus **ne demande ni ne stocke jamais** de mot de passe sudo, et n'écrit jamais `sudo` sans `-n`.

## Hôtes exclus

Les hôtes **Windows** et **« agent seul »** (sans accès SSH) sont **non applicables** : grisés dans l'interface avec la raison, refusés (409) à l'audit et à la planification, et **exclus de la moyenne du parc**.

## Profils

Trois profils, réglables par un administrateur de l'hôte : **Poste de travail**, **Serveur** (défaut), **Raspberry Pi**. Un contrôle absent du profil est « non applicable » (par exemple, auditd et fail2ban ne sont pas demandés à un poste de travail). Le changement est journalisé.

## Exceptions justifiées

Un administrateur peut écarter un contrôle **en échec** pour un hôte, ou pour **tous les hôtes**, avec une **justification obligatoire** (10 à 500 caractères). Elle est journalisée avec son texte, affichée dans l'écran et **imprimée dans chaque rapport**. Une exception ne cache pas un contrôle conforme ; elle se retire en un clic.

## Corrections guidées

Pour les contrôles qui s'y prêtent (réglages SSH, pare-feu ufw, services obsolètes, droits de fichiers, noyau, mises à jour automatiques), le bouton **Corriger…** montre **exactement** les commandes, le moyen d'annuler, et exige :

- l'**administrateur de l'hôte** ;
- **`confirm: true` et le nom exact de l'hôte retapé** (confirmation renforcée) ;
- l'**interrupteur général des playbooks** activé (voir [Playbooks](Playbooks)) ;
- un contrôle **réellement en échec** au dernier audit.

Une correction qui peut **couper l'accès** (SSH, pare-feu) pose d'abord, **sur l'hôte**, un filet. Depuis la **1.4.4**, tout ce filet vit dans un **dossier privé** `/var/lib/corvus-rb-<identifiant>/` (propriété de root, mode 700), **jamais dans `/var/tmp` ni `/tmp`** : ces dossiers sont partagés, et un compte local hostile pouvait y créer à l'avance les fichiers du filet (voir [Sécurité](Securite)). Chaque étape **échoue fermée** : si le filet ne peut pas être posé et vérifié, **rien n'est modifié** et la correction s'arrête en « échec ».

0. création du **dossier privé** (sans `-p` : un dossier ou un lien déjà présent est refusé), puis vérification : c'est un dossier, pas un lien, et il appartient à root ;
1. sauvegarde de la configuration, dans ce dossier ;
2. une **minuterie détachée** (180 s) qui restaurera la sauvegarde et rechargera le service **même si la session SSH tombe**. Son script n'est lancé que s'il appartient à root et n'est modifiable que par lui ; Corvus **vérifie ensuite que la minuterie tourne** (PID vivant, ligne de commande = le script attendu) avant de toucher à quoi que ce soit ;
3. le changement, validé (`sshd -t`) — en cas de refus, restauration immédiate ;
4. Corvus ouvre une **nouvelle connexion** : réussie, il désarme la minuterie (en ne tuant **que** le processus qu'il a lancé : le PID est lu dans le dossier privé et vérifié) ; échouée, la minuterie de l'hôte **rend l'accès toute seule** et Corvus l'écrit (« accès coupé : configuration restaurée automatiquement »). Si l'hôte ne revient pas, il le dit aussi (« lost ») et indique quoi restaurer à la console : `/var/lib/corvus-rb-<identifiant>/bak`.

Aucune correction n'est **jamais automatique** : ni planifiée, ni déclenchée par une alerte (`autoAutorise` reste faux). Les playbooks fabriqués pour les corrections sont **réservés** : la route générique des playbooks refuse de les lancer (audit 1.4).

## Rapports

**Rapport (HTML)** : une page **autonome et imprimable** (aucun script, aucune image, police ou feuille de style externe, aucun lien ; politique CSP stricte). Tout texte venu d'un hôte est échappé. Elle montre la date, la version de Corvus, le score et la couverture, chaque contrôle, les non vérifiables et non applicables, les exceptions justifiées, et l'état des mises à jour. **JSON** : mêmes données, champs fixes. Les rapports ne contiennent **ni adresse, ni compte, ni secret**. Un rapport **de parc** existe aussi (hôtes accordés seulement). Chaque export est journalisé.

## Droits

| Qui | Peut |
|---|---|
| Lecteur | voir scores, historique, différences, rapports **de ses hôtes** |
| Opérateur | en plus : lancer un audit (hôte ou groupe — **tous** les hôtes du groupe lui doivent être accordés, sinon 404 et rien ne part) |
| Administrateur | en plus : profil, exceptions, corrections guidées |

Un hôte non accordé est **404**, jamais 403. Les routes d'audit passent par le plafond **strict** du limiteur de débit.

## Historique et différences

Les 60 derniers audits de chaque hôte (et au plus un an) sont conservés : courbe de score, et **différence** avec l'audit précédent (régressions, corrections, autres changements).

## Les contrôles (29)

SSH : connexion root directe, authentification par mot de passe, mots de passe vides, algorithmes obsolètes, redirection X11, essais d'authentification. Comptes : second compte UID 0, comptes sans mot de passe, shell sur comptes système, UID partagés, durée de vie des mots de passe. sudo : `NOPASSWD`. Pare-feu actif. Services : obsolètes (telnet, rsh, tftp, ftp), sensibles exposés (bases de données, caches…), inutiles. Permissions : fichiers de comptes, `sshd_config`, fichiers de `/etc` modifiables par tous. Mises à jour : automatiques, redémarrage nécessaire. Horloge synchronisée. Journaux persistants, auditd. Noyau : ASLR, SYN cookies, redirections ICMP ; AppArmor/SELinux ; fail2ban. Le détail (pourquoi, comment corriger) est dans l'écran, et dans `GET /api/posture/checks`.

## Ce qui est validé, et ce qui ne l'est pas

Validé par des tests : liste blanche (dont de nombreuses tentatives de glisser une commande modifiante), chaque contrôle sur sortie conforme / non conforme / illisible / non vérifiable, moteur contre un vrai shell, droits (4 rôles + hôte non accordé), variantes de casse, rapports, interface dans un vrai navigateur, et le scénario « **accès coupé → retour arrière automatique** » avec un hôte simulé (faux sshd, vrai bash).

**Pas validé** : les contrôles et corrections sur de **vraies** machines Debian, Fedora, Alpine ou Arch (les sorties de test sont écrites d'après la documentation des outils) ; le retour arrière sur un **vrai** `sshd` ; le comportement de `sudo -n` selon la configuration réelle de chaque hôte. Voir [Limites connues](Limites-connues). Depuis la 1.4.4, le **dossier privé du filet** (`/var/lib/corvus-rb-…`, propriétaire, ligne de commande de la minuterie) n'a été exécuté pour de bon que par la CI Linux, jamais sur un vrai hôte.
