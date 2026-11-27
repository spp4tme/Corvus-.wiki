# Où l'héberger : PC, serveur ou Raspberry Pi ?

Corvus doit tourner sur une machine **membre du tailnet**, ou joignable par un tunnel SSH. Deux familles d'hébergement.

| | **(a) Sur un PC** | **(b) Sur un serveur Linux ou un Raspberry Pi toujours allumé** ⭐ |
|---|---|---|
| Mise en place | La plus simple : `npm start` ou le script Windows | Script d'installation Linux ou Docker |
| Disponibilité | ❌ PC éteint ou en veille = Corvus inaccessible depuis le téléphone | ✅ Accessible en permanence, de partout via Tailscale |
| Sessions tmux | Elles vivent sur les hôtes cibles, mais vous ne pouvez pas les rouvrir si le PC dort | ✅ Rouvrables à tout moment depuis le téléphone |
| Notifications push | Seulement quand le PC tourne | ✅ En continu |
| Consommation | PC allumé | ~3–5 W (Pi) ; ~100 Mo de RAM pour Corvus |
| Matériel | Rien de plus | Tout Linux avec systemd (x86_64 ou arm64) : VPS, mini-PC, NAS, Pi 3B+/4/5 en **Raspberry Pi OS 64 bits** |

**Recommandation : (b)**, avec Tailscale installé dessus. Corvus devient votre « bastion » personnel, joignable depuis le téléphone
à tout moment. Le PC reste utile pour essayer Corvus ou s'en servir ponctuellement.

## Choisir son installation

```mermaid
flowchart TD
    A{"Machine toujours allumée ?"} -- oui --> B{"Linux avec systemd ?"}
    A -- non --> W["Démarrage rapide, ou script Windows / macOS"]
    B -- oui --> L["Script install-linux.sh (recommandé)"]
    B -- "non, ou vous aimez Docker" --> D["Image Docker"]
```

- Linux avec systemd : [Installation sur Linux](Installation-Linux).
- Docker : [Installation avec Docker](Installation-Docker).
- Windows ou macOS : [Installation sur Windows et macOS](Installation-Windows-et-macOS).

## Raspberry Pi : conseils

- Utilisez **Raspberry Pi OS 64 bits** (ou Ubuntu 64 bits).
- Placez les données lourdes sur un **SSD** plutôt que sur la carte SD : voir [Stockage et sauvegardes](Stockage-et-sauvegardes).
- Corvus ne prend qu'environ 100 Mo de RAM ; un Pi 3B+ suffit pour un usage personnel.
