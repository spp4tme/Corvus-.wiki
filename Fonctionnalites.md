# Fonctionnalités

## Vue d'ensemble

```mermaid
flowchart LR
    T["Téléphone / PC<br/>navigateur ou PWA"] -- "HTTPS (tailscale serve)<br/>+ WebSocket" --> C["Corvus<br/>Node.js · SQLite"]
    C -- "SSH / SFTP" --> H["Machines du tailnet"]
    A["Agent Corvus<br/>Rust · facultatif"] -. "WebSocket sortant<br/>Ed25519 mutuel" .-> C
    A --- H
```

| Module | Ce qu'il fait |
|---|---|
| **Hôtes** | Ajout, modification, suppression ; alias, icône, groupes, épingles ; **état en continu** (« en ligne · 23 ms » / « injoignable depuis 12 min », sonde TCP de fond, alerte après 5 min) ; auth par mot de passe, clé privée (+ passphrase) ou agent SSH ; bouton **Tester la connexion** ; import depuis `tailscale status --json`. |
| **Terminal** | Onglets multiples (xterm.js), thèmes, taille de police, redimensionnement du PTY, **barre de touches mobile**, clavier externe, **OSC 52** (copie vers le presse-papiers), **reconnexion WebSocket automatique** (reprise à l'octet près), **mode tmux** pour survivre aux coupures, **défilement de l'historique au doigt**. Voir [Terminal sur mobile](Terminal-sur-mobile). |
| **Claude Code** | Onglet **Claude** : lance `claude` dans une session tmux dédiée, liste des sessions actives. Voir [Claude Code](Claude-Code). |
| **Fichiers** | Navigation SFTP, envoi (progression, glisser-déposer), téléchargement, nouveau dossier, renommer / déplacer, supprimer, **éditeur texte** (≤ 2 Mo, détection de conflit), aperçu d'images, **copie d'un hôte à l'autre** (1.1 : [détails](Copie-d-hote-a-hote)). |
| **Git** | Statut, branches (checkout, suivi, création), historique, diff, stage / unstage, commit, `pull --ff-only`, push, fetch, découverte des dépôts. |
| **Supervision** | CPU (global et **par cœur**), RAM, swap, disques, **E/S disque** (débit, IOPS), réseau, **TCP**, uptime, charge, température (Pi), graphiques temps réel (3 s), **historique stocké** (1 h, 24 h, 7 jours, 1 an), processus (kill), **Docker** (liste, start / stop / restart, logs). |
| **Journal** | Journal d'audit à **chaînage cryptographique** (SHA-256 : toute modification est détectable ; voir [Sécurité](Securite)). |
| **Enregistrements** | Chaque session de terminal est enregistrée et se relit comme une vidéo ; **recherche plein texte** dans une ou toutes les sessions et **export `.cast`** (1.1). Voir [Enregistrements](Enregistrements-et-partage). |
| **Partage en direct** | Ouvrir un terminal à un autre compte en spectateur ou co-pilote. |
| **Commandes** | **Snippets**, **exécution sur plusieurs hôtes**, **routines** détectées dans l'historique. |
| **Barre de commande** | Suggestions **sans IA**, **analyse des commandes risquées**, mode **annulable**. Voir [Barre de commande](Barre-de-commande). |
| **Admin** | Façon Cockpit : services systemd, **journal en direct**, pare-feu, utilisateurs, **mises à jour en attente**, règle **sudoers limitée**. |
| **Comptes** | Comptes nominatifs, **TOTP obligatoire**, **passkeys**, rôles, droits par hôte, jetons d'API. Voir [Comptes et rôles](Comptes-et-roles). |
| **Stockage** | SQLite (option : SSD externe), rétention, **sauvegarde chiffrée en un bouton**. Voir [Stockage et sauvegardes](Stockage-et-sauvegardes). |
| **Rembobiner** *(agent)* | Surveillance des fichiers, versions chiffrées côté serveur, curseur de temps, restauration confirmée. [Détails](Rembobiner). |
| **Prévisualiser** *(agent root)* | Une commande risquée s'exécute dans un bac à sable sans réseau. [Détails](Previsualiser). |
| **Radiographie** *(agent)* | Processus, lignée, connexions ; geler, dégeler, arrêter. **Empreinte du normal**. [Détails](Radiographie-et-empreinte). |
| **Anti-ransomware** *(agent)* | Fichiers pièges, rafales de fichiers chiffrés, isolement réseau. [Détails](Anti-ransomware). |
| **Comparer** *(1.1)* | Un fichier de configuration lu sur 2 à 5 hôtes, différences côte à côte, valeurs sensibles masquées. [Détails](Comparer). |
| **Partager vers Corvus** *(1.1)* | Envoyer une photo ou un fichier depuis le menu Partager (Android, ordinateur) ; iPhone : [Raccourci Apple](Raccourci-iPhone). [Détails](Partager-vers-Corvus). |
| **Services web** | Ouvre une interface web privée du tailnet via un proxy isolé. |
| **Notifications** | Push pour **chaque événement du journal et chaque alerte**, au choix de chaque compte (par catégorie ou événement, 1.4.2), avec les boutons **Ouvrir**, **Acquitter** et **Isoler…** (1.1) ; alertes coupées par hôte ; « Tout acquitter » dans le Journal. Voir [Notifications](Notifications). |
| **Dictée vocale** | Dictée, commandes parlées et symboles (Web Speech API). |

Interface **mobile d'abord** : thème sombre, cibles tactiles ≥ 44 px, zones sûres iOS, clavier virtuel qui ne masque pas le terminal.
Sur ordinateur : rail latéral. Écrans pris en charge jusqu'à 320 px de large.

## Visite guidée

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/terminal.png" alt="Terminal SSH à onglets"><br><b>Terminal</b> : onglets, barre de commande avec suggestions, reprise après coupure (tmux).</td>
<td width="50%"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/supervision.png" alt="Supervision en temps réel"><br><b>Supervision</b> : CPU par cœur, mémoire, E/S, réseau, disques, historique jusqu'à un an, Docker.</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/fichiers.png" alt="Gestionnaire de fichiers SFTP"><br><b>Fichiers</b> : SFTP, envoi avec progression, éditeur, aperçu d'images.</td>
<td><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/git.png" alt="Git distant"><br><b>Git</b> : statut, branches, historique, diff, commit, push, depuis le téléphone.</td>
</tr>
</table>

### La défense (avec l'agent)

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/rembobiner.png" alt="Rembobiner"><br><b>Rembobiner</b> : un curseur de temps montre ce qu'un retour en arrière changerait ; restauration confirmée, jamais automatique.</td>
<td width="50%"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/previsualisation.png" alt="Prévisualisation"><br><b>Prévisualiser</b> : la commande risquée s'exécute dans un bac à sable sans réseau.</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/radiographie.png" alt="Radiographie"><br><b>Radiographie</b> : qui a lancé quoi, via quelle session SSH.</td>
<td><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/empreinte.png" alt="Empreinte du normal"><br><b>Empreinte du normal</b> : 14 jours d'apprentissage, puis alerte sur tout élément jamais vu.</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/alertes-ransomware.png" alt="Alertes anti-ransomware"><br><b>Anti-ransomware</b> : fichiers pièges, rafales de fichiers chiffrés, isolement réseau optionnel.</td>
<td><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/commande-risquee.png" alt="Commande risquée"><br><b>Commandes risquées</b> : analysées avant l'envoi ; annulables, prévisualisables ou « sans filet ».</td>
</tr>
</table>

> Captures générées automatiquement par `scripts/captures.mjs` à partir d'une instance de démonstration (faux serveur SSH, vrai agent,
> faux ransomware) : aucune donnée réelle.

## Services web

Corvus ouvre l'interface web d'un service privé de votre tailnet via un **proxy isolé** : cibles limitées aux adresses Tailscale et
loopback (vérifiées après résolution DNS), accès par jeton aléatoire, page servie dans un bac à sable sans cookies. Les applications
qui exigent une connexion par cookie ou des chemins absolus s'affichent mal : ouvrez-les alors directement via `http://machine:port`.
Pour le LAN : `CORVUS_PROXY_ALLOW_PRIVATE=1`.

## Administration façon Cockpit

Par hôte : services systemd (état, démarrer, arrêter, redémarrer), journal en direct filtrable, pare-feu (ufw en lecture-écriture,
nftables en lecture), utilisateurs, mises à jour en attente. Les actions root passent par `sudo -n` : **aucun mot de passe n'est
stocké**. L'onglet *Sudo* génère une règle **limitée** aux actions de Corvus (pas de shell, pas de `journalctl` ni `less` qui
permettraient d'en sortir), à installer avec `sudo visudo -cf` après relecture. Garde-fous : Corvus refuse de bloquer son propre port
SSH ou de verrouiller le compte SSH qu'il utilise. Les mises à jour s'installent **dans un terminal** : la commande est tapée, jamais
validée à votre place.

## Commandes, snippets et routines

- **Snippets** : par hôte ou globaux.
- **Exécution sur plusieurs hôtes** : résultats côte à côte.
- **Routines** : *Commandes → Routines* importe `~/.bash_history` / `~/.zsh_history`, repère les suites de commandes répétées et en fait un
  bouton. Réimporter remplace l'import précédent.
