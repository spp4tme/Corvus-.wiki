# Mises à jour des hôtes (1.4)

Corvus liste les mises à jour en attente d'un hôte Linux, signale celles de **sécurité** et le **redémarrage nécessaire**, et peut les **appliquer** après confirmation. L'écran est dans **Conformité**, sous chaque hôte ; les rapports reprennent ces informations.

## Gestionnaires pris en charge

| Distribution | Gestionnaire | Mises à jour de sécurité | Redémarrage nécessaire | Dernière mise à jour |
|---|---|---|---|---|
| Debian, Ubuntu, Raspberry Pi OS | `apt` | oui (origine « security ») | oui (`/var/run/reboot-required`) | oui |
| Fedora, RHEL et dérivés | `dnf`, sinon `yum` | `dnf` : oui ; `yum` : non | `dnf` : oui | non |
| Alpine | `apk` | non | non détecté | non |
| Arch | `pacman` | non | non détecté | non |
| SUSE | `zypper` | oui | non détecté | non |

Ce que Corvus **ne détecte pas** est affiché « non détecté », jamais deviné.

## L'analyse (lecture seule)

Commandes de lecture fixes, sans paramètre libre (simulation `apt-get -s`, `dnf --cacheonly check-update`, `apk version -l '<'`, `pacman -Qu`…). Elles ne mettent à jour **aucun** index : l'information vaut ce que vaut le cache de l'hôte. Sans les droits nécessaires, l'analyse est **non vérifiable** (et jamais « à jour »). Les paquets listés sont limités à 500.

## Appliquer

- **Confirmation obligatoire** (`confirm: true`). Une analyse préalable est exigée (elle fixe le gestionnaire).
- **Droits** : opérateur sur l'hôte ; pour un groupe, **tous** les hôtes du groupe doivent être accordés (sinon 404 et rien ne part). Hôtes Windows et « agent seul » : refusés (409).
- **`sudo -n` ou root exigé.** Sinon refus clair : Corvus ne demande ni ne mémorise de mot de passe sudo.
- **Un seul verrou par hôte** : deux applications simultanées sur le même hôte → la seconde est refusée. Trois hôtes en parallèle au plus.
- **Fenêtre de maintenance** (facultative, réglée par un administrateur) : hors fenêtre, refusé ; un administrateur peut passer outre explicitement (journalisé).
- **Sortie en direct** pendant l'opération (conservée en mémoire seulement, bornée, nettoyée ; jamais dans le journal ni en base).
- **Annulation sûre** : demandée pendant une transaction du gestionnaire de paquets, elle prend effet **entre deux transactions**, jamais au milieu (tuer apt/dpkg/rpm à moitié laisserait l'hôte dans un état incohérent).
- **Jamais de redémarrage automatique.** Si un redémarrage est nécessaire, Corvus le dit ; vous le faites vous-même.
- **La session SSH n'est pas un point de fragilité** : chaque étape ignore le signal de coupure (`HUP`) ; si la connexion tombe, la transaction se poursuit sur l'hôte. Après un échec, Corvus vérifie que l'hôte reste joignable et le dit.
- **Verrou dpkg/rpm tenu par un autre processus** (mises à jour automatiques, autre session) : expliqué en français, **jamais forcé**. Un `dpkg` interrompu : expliqué, avec la réparation **à faire à la main** ; Corvus ne la lance jamais. Disque plein et dépôts injoignables : expliqués.
- **Sécurité seulement** : possible pour `dnf` et `zypper` ; refusé (409) pour les autres, qui ne savent pas le faire.
- Les commandes d'application sont une **liste fermée** (par gestionnaire) ; aucun nom de paquet ni option ne vient de l'extérieur.

## Instantané avant la mise à jour

**Non pris en charge dans cette version** : aucune intégration à Proxmox ni à Rembobiner n'existe dans Corvus 1.4, donc l'option est refusée (409 `SNAPSHOT_UNAVAILABLE`) plutôt que de faire croire à une protection. Faites votre instantané vous-même avant d'appliquer.

## Ce qui est validé, et ce qui ne l'est pas

Validé par des tests : analyse par gestionnaire (sorties simulées de Debian, Fedora, Alpine, Arch, SUSE), listes fermées, verrou unique, annulation entre transactions, fenêtre de maintenance, échecs expliqués, coupure de connexion, droits, variantes de casse, diffusion de sortie contre un vrai OpenSSH simulé.

**Pas validé** : application de mises à jour sur de **vraies** machines ; les formats de sortie réels des gestionnaires (les analyseurs sont écrits d'après leur documentation) ; la survie d'une transaction à une coupure SSH sur un vrai sshd.
