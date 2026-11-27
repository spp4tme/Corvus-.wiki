# Tailscale, HTTPS et PWA

## Exposer Corvus sur le tailnet (`tailscale serve`)

Corvus écoute par défaut sur **127.0.0.1** uniquement. `tailscale serve` le publie en **HTTPS, seulement sur votre tailnet**, avec un
certificat valide `*.ts.net`. Il faut activer MagicDNS et les certificats HTTPS dans la console Tailscale (onglet DNS).

```bash
sudo tailscale serve --bg --https=443 http://127.0.0.1:7680
tailscale serve status
```

Corvus est alors joignable sur **`https://<machine>.<tailnet>.ts.net`** depuis tous vos appareils connectés à Tailscale. Corvus
autorise automatiquement cette origine si le CLI `tailscale` est présent sur la machine ; sinon, définissez
`CORVUS_ALLOWED_ORIGINS` (voir [Configuration](Configuration)).

> ⚠️ **N'utilisez jamais `tailscale funnel`** : il publierait Corvus, donc un accès shell à vos machines, sur **Internet**.
> N'ouvrez pas non plus le port 7680 sur votre box.

**Alternative sans HTTPS** : `BIND=100.x.y.z` (IP Tailscale de la machine), puis `http://100.x.y.z:7680`. Cela fonctionne, mais sans
HTTPS : pas d'installation PWA sur iOS, pas de notifications push, presse-papiers limité.

**Autre alternative, sans rien installer** : un tunnel SSH, `ssh -L 7680:127.0.0.1:7680 utilisateur@serveur`, puis
<http://127.0.0.1:7680>.

Vous pouvez en plus restreindre l'accès avec les **ACL Tailscale** : n'autoriser que vos appareils vers le port 443 de la machine
Corvus. Voir [Sécurité](Securite).

## Installer la PWA

Ouvrez d'abord `https://<machine>.<tailnet>.ts.net` sur l'appareil, connecté à Tailscale.

| Plateforme | Installation |
|---|---|
| **iPhone / iPad** (Safari) | Bouton **Partager** → **Sur l'écran d'accueil** → Ajouter. Corvus s'ouvre en plein écran. Les notifications push exigent iOS 16.4+ et se règlent **depuis l'app installée** (Réglages → Notifications). |
| **Android** (Chrome) | Menu ⋮ → **Installer l'application** (ou bannière « Ajouter à l'écran d'accueil »). |
| **Windows / macOS / Linux** (Chrome, Edge) | Icône **Installer** dans la barre d'adresse, ou menu → *Installer Corvus*. |
| Firefox desktop | Pas d'installation PWA : utilisez Corvus dans un onglet. |

La coquille de l'application reste disponible hors ligne (service worker). Sans réseau, elle indique que le serveur est injoignable.
La connexion (mot de passe + code TOTP) est demandée une fois par appareil (session de 30 jours).

## Astuces pour le clavier mobile

- La barre de touches reste au-dessus du clavier virtuel.
- **Ctrl** et **Alt** s'appliquent à la **touche suivante** : Ctrl puis `c` = ^C.
- Un clavier Bluetooth fonctionne directement.

Voir aussi [Terminal sur mobile](Terminal-sur-mobile).

<p align="center">
<img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/mobile-hotes.png" alt="Hôtes sur mobile" width="240">
&nbsp;
<img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/mobile-supervision.png" alt="Supervision sur mobile" width="240">
&nbsp;
<img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/mobile-rembobiner.png" alt="Rembobiner sur mobile" width="240">
</p>
