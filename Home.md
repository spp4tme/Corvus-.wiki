<div align="center">

<img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/public/icons/icon-512.png" alt="Logo Corvus" width="160">

# Bienvenue dans le wiki de Corvus

**Votre bastion SSH de poche, et le gardien de vos machines.**

</div>

Corvus est une application **auto-hébergée, gratuite, sans cloud, sans télémétrie et sans IA** : un terminal SSH à onglets,
un gestionnaire de fichiers SFTP, du git distant, de la supervision et du Docker, utilisables depuis le navigateur d'un téléphone
ou d'un PC, sur votre réseau **Tailscale**. Un **agent** facultatif (Rust) ajoute la défense : rembobiner les fichiers,
prévisualiser une commande risquée, radiographier les processus, détecter l'inhabituel et bloquer un ransomware.

![Corvus : la liste des hôtes](https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/hotes.png)

## Par où commencer ?

| Vous voulez… | Page |
|---|---|
| Essayer Corvus en une minute | [Démarrage rapide](Demarrage-rapide) |
| Savoir où l'héberger (PC, serveur, Raspberry Pi) | [Où l'héberger](Choisir-ou-heberger) |
| Un service permanent sur Linux / Raspberry Pi | [Installation sur Linux](Installation-Linux) |
| Docker | [Installation avec Docker](Installation-Docker) |
| Windows ou macOS | [Installation sur Windows et macOS](Installation-Windows-et-macOS) |
| L'utiliser depuis le téléphone, en HTTPS | [Tailscale et PWA](Tailscale-et-PWA) |
| Protéger un hôte avec l'agent | [L'agent : vue d'ensemble](Agent-vue-d-ensemble) puis [installation de l'agent](Agent-installation) |
| Automatiser des commandes sur vos hôtes (1.3) | [Playbooks](Playbooks), [Planification et déclencheurs](Planification-et-declencheurs) |
| Mesurer et améliorer la sécurité de vos hôtes, gérer les mises à jour (1.4) | [Audit de posture](Audit-de-posture), [Mises à jour des hôtes](Mises-a-jour-des-hotes) |
| Mettre l'agent sur Windows ou macOS (1.2) | [Installation sur Windows et macOS](Installation-Windows-et-macOS) |
| Comparer une configuration entre hôtes | [Comparer](Comparer) |
| Envoyer une photo vers un hôte | [Partager vers Corvus](Partager-vers-Corvus), [Raccourci iPhone](Raccourci-iPhone) |
| Scripter Corvus | [API](API) |
| Comprendre la sécurité | [Sécurité](Securite) |
| Résoudre un problème | [Dépannage](Depannage) |

## Tout le wiki

**Installer**
[Démarrage rapide](Demarrage-rapide) · [Où l'héberger](Choisir-ou-heberger) · [Linux](Installation-Linux) ·
[Docker](Installation-Docker) · [Windows et macOS](Installation-Windows-et-macOS) · [Tailscale et PWA](Tailscale-et-PWA) ·
[Mise à jour et désinstallation](Mise-a-jour-et-desinstallation)

**Configurer**
[Configuration](Configuration) · [Stockage et sauvegardes](Stockage-et-sauvegardes) · [Comptes et rôles](Comptes-et-roles)

**Utiliser**
[Fonctionnalités](Fonctionnalites) · [Terminal sur mobile](Terminal-sur-mobile) · [Barre de commande et annulation](Barre-de-commande) ·
[Claude Code](Claude-Code) · [Notifications](Notifications) · [Enregistrements, recherche et partage](Enregistrements-et-partage)

**Nouveau en 1.1**
[Comparer](Comparer) · [Copie d'hôte à hôte](Copie-d-hote-a-hote) · [Partager vers Corvus](Partager-vers-Corvus) ·
[Raccourci iPhone](Raccourci-iPhone) · [Recherche dans les replays](Enregistrements-et-partage) · [Boutons des notifications](Notifications)

**Automatiser**
[API](API)

**Défendre avec l'agent**
[Vue d'ensemble](Agent-vue-d-ensemble) · [Installation](Agent-installation) · [Droits](Agent-droits) ·
[Rembobiner](Rembobiner) · [Prévisualiser](Previsualiser) · [Radiographie et empreinte du normal](Radiographie-et-empreinte) ·
[Anti-ransomware](Anti-ransomware) · [Isolement réseau](Isolement-reseau) · [Protocole](Agent-protocole)

**Comprendre et contribuer**
[Sécurité](Securite) · [Architecture](Architecture) · [Releases et paquets](Releases-et-paquets) · [Tests et CI](Tests-et-CI) ·
[Limites connues](Limites-connues) · [Dépannage](Depannage) · [Questions fréquentes](FAQ) · [Contribuer](Contribuer) · [Glossaire](Glossaire)

## Principes du projet

- **Il reste chez vous** : pas de compte, pas de cloud tiers, pas de télémétrie. Corvus s'appuie sur Tailscale, il ne réinvente pas le VPN.
- **Il est honnête** : règles et statistiques, **jamais d'IA** dans l'application. Toute action destructive demande une confirmation
  explicite et laisse une trace dans un journal à chaînage cryptographique (toute modification est détectable).
- **Il est léger** : environ 100 Mo de RAM pour Corvus sur un Raspberry Pi ; l'agent est un binaire statique de 3 Mo.
- **Il est vérifiable** : dépendances du serveur 100 % JavaScript (`npm run check:pure`), tests sur x86_64 et ARM64, binaires publiés avec leur SHA-256.

Dépôt : <https://github.com/spp4tme/Corvus-> · Licence MIT.
