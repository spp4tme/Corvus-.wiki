# Questions fréquentes

### Corvus envoie-t-il des données à un service externe ?
Non : pas de cloud, pas de télémétrie, pas de compte. Les seuls contacts sortants sont ceux que vous déclenchez : SSH vers vos hôtes, et les
services de push des navigateurs si vous activez les notifications.

### Y a-t-il de l'IA dans Corvus ?
Non. Les suggestions, l'analyse des commandes risquées et l'empreinte du normal reposent sur des règles et des statistiques. L'onglet
**Claude** ne fait que lancer l'outil Claude Code, installé sur vos hôtes ([Claude Code](Claude-Code)).

### Dois-je installer l'agent ?
Non. Sans agent, Corvus fonctionne par SSH : terminal, fichiers, git, supervision, Docker, journal, enregistrements. L'agent ajoute la
défense : [Rembobiner](Rembobiner), [Prévisualiser](Previsualiser), [Radiographie](Radiographie-et-empreinte),
[anti-ransomware](Anti-ransomware).

### L'agent ouvre-t-il un port sur mes machines ?
Non : il se connecte **vers** Corvus (WebSocket sortant). Voir [Vue d'ensemble de l'agent](Agent-vue-d-ensemble).

### Le serveur Corvus peut-il exécuter n'importe quoi sur l'hôte via l'agent ?
Non. Il n'existe **aucune** action « exécuter une commande ». Seules des actions nommées (restaurer un fichier, geler un processus, isoler le
réseau…) existent, et l'agent valide chacune. Voir [Protocole](Agent-protocole).

### Puis-je l'exposer sur Internet ?
**Non.** Un accès à Corvus est un accès shell à vos machines. Utilisez Tailscale ([Sécurité](Securite)). Corvus refuse même de s'attacher à
une IP publique.

### Quelle est la différence entre Tailscale Serve et Funnel ?
*Serve* publie sur votre tailnet seulement. *Funnel* publie sur Internet : **ne l'utilisez jamais** pour Corvus.

### Faut-il Tailscale ?
Corvus s'appuie sur lui pour l'accès à distance et le HTTPS. Sans lui, vous pouvez utiliser un tunnel SSH, mais sans HTTPS : pas de PWA sur
iOS, pas de notifications. Voir [Tailscale et PWA](Tailscale-et-PWA).

### Sur quelle machine l'installer ?
Une machine toujours allumée, idéalement un Raspberry Pi ou un petit serveur : [Où l'héberger](Choisir-ou-heberger).

### Quelle quantité de mémoire ?
Environ 100 Mo pour Corvus sur un Raspberry Pi ; l'agent est un binaire statique de 3 Mo.

### Que se passe-t-il si je perds mon téléphone ?
Un administrateur désactive votre compte ou réinitialise votre TOTP (cela coupe vos sessions) ; retirez aussi l'appareil du tailnet.

### Que se passe-t-il si je perds ma passphrase maître ?
Les secrets (mots de passe et clés des hôtes) sont **perdus** ; il faudra les ressaisir. Gardez-la dans un gestionnaire de mots de passe.

### Mes sessions de terminal sont-elles enregistrées avec mes mots de passe ?
Seule la **sortie** est enregistrée, jamais les frappes : un mot de passe tapé pour `sudo` n'apparaît donc pas. Voir
[Enregistrements et partage](Enregistrements-et-partage).

### « Annuler » une commande, est-ce fiable ?
Pour les fichiers déductibles des arguments, oui ; pour le reste (réseau, services, paquets, bases de données), non, et Corvus l'affiche à
chaque fois. [Barre de commande](Barre-de-commande).

### Rembobiner peut-il restaurer tout un disque ?
Non : il surveille des dossiers choisis (`/etc` et les crontabs par défaut) et restaure des **fichiers** (≤ 512 Ko) que vous cochez.
[Rembobiner](Rembobiner).

### L'isolement réseau peut-il me couper de mon hôte ?
Il laisse passer Tailscale et le serveur Corvus, mais testez sur un hôte non critique, avec une durée courte et un accès console :
[Isolement réseau](Isolement-reseau).

### Windows ou macOS, est-ce pris en charge ?
Pour **héberger** Corvus, oui (script Windows, `npm start` sur macOS ; le script Windows n'a pas encore été éprouvé). Les **hôtes** supervisés par SSH peuvent être Windows (OpenSSH Server ; fonctions POSIX désactivées ; terminal et SFTP essayés contre un vrai OpenSSH pour Windows). L'**agent** existe pour Linux (complet), **Windows** et **macOS** (lecture seule ; macOS expérimental, jamais essayé sur un Mac réel) : [Installation sur Windows et macOS](Installation-Windows-et-macOS).

### Puis-je suivre un PC sans l'ouvrir en SSH, sans utilisateur ni mot de passe ?
Oui : ajoutez-le comme hôte **« agent seul »** (méthode d'authentification « Aucune ») et installez-y l'agent. Pas de terminal ni de fichiers dans ce cas, seulement ce que fait l'agent :
[Agent : installation](Agent-installation).

### Puis-je envoyer une photo de mon iPhone vers un hôte ?
Oui, avec un **Raccourci Apple** qui appelle l'API avec un jeton personnel : [Raccourci iPhone](Raccourci-iPhone). Safari ne permet pas à Corvus d'apparaître dans le menu Partager ; sur Android et ordinateur, c'est possible : [Partager vers Corvus](Partager-vers-Corvus).

### Un jeton d'API volé peut-il me créer des accès cachés ?
Non : depuis la 1.1, un jeton ne peut ni créer de jeton, ni enregistrer de passkey, ni créer de compte. Il agit pourtant avec les droits de son compte tant qu'il n'est pas **révoqué** (il n'expire pas) : révoquez-le dans *Réglages → Mon compte*.

### Le journal est-il « infalsifiable » ?
Non, et Corvus ne le prétend plus : il est **à chaînage cryptographique** — toute modification est *détectable*. Un attaquant root sur le serveur peut le réécrire entièrement ; **notez l'empreinte de tête ailleurs** (`sudo corvus journal-head`).

### Que se passe-t-il si je lance Corvus sans passphrase maître ?
Il fonctionne, mais les secrets de vos hôtes sont chiffrés avec une clé stockée à côté de la base : copier le dossier suffit à les lire. Corvus vous avertit (installation, bandeau, réglages). [Sécurité](Securite).

### Comment mettre à jour ?
[Mise à jour et désinstallation](Mise-a-jour-et-desinstallation). Vos données sont conservées.

### Mon score de posture est de 100 : mon hôte est-il sûr ?
Pas forcément. Regardez la **couverture** : les contrôles « non vérifiables » (pas de `sudo -n`, outil absent) et « non applicables » ne pénalisent pas le score, mais ils ne prouvent rien non plus. Et ces contrôles sont une trentaine de bonnes pratiques, pas un référentiel. [Audit de posture](Audit-de-posture).

### Pourquoi « non vérifiable » plutôt que « en échec » ?
Parce que ne pas pouvoir lire un fichier de root n'est pas une faille. Donnez à Corvus un `sudo -n` limité (écran Admin → Sudo) pour que ces contrôles puissent être mesurés. Corvus ne demande jamais de mot de passe sudo.

### Une correction peut-elle me couper l'accès à l'hôte ?
Elle peut, et c'est pourquoi Corvus pose d'abord **sur l'hôte** une minuterie qui restaure la configuration si l'accès ne revient pas. Vous devez de plus retaper le nom de l'hôte. Ce filet a été testé avec un hôte simulé, pas sur un vrai `sshd` : gardez une console de secours. [Audit de posture](Audit-de-posture).

### Corvus peut-il redémarrer mes hôtes après une mise à jour ?
Non, jamais. Il indique qu'un redémarrage est nécessaire. [Mises à jour des hôtes](Mises-a-jour-des-hotes).

### Comment signaler un bug ou proposer une amélioration ?
Une issue sur <https://github.com/spp4tme/Corvus-/issues>. Voir aussi [Contribuer](Contribuer).
