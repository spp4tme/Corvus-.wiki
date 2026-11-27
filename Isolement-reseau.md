# Isolement réseau (agent, droits complets)

L'isolement coupe un hôte du réseau pour **stopper une attaque en cours**, tout en gardant un accès pour intervenir.

## Ce qui reste joignable

L'agent pose une table nftables `inet corvus_isolate` (priorité −300, politique `drop` en entrée et en sortie), sauf pour :

- l'interface `lo` ;
- l'interface `tailscale0` ;
- le trafic marqué `0x80000` (paquets de `tailscaled`, dont WireGuard direct) et `udp/41641` ;
- les **adresses du serveur Corvus** ;
- les adresses données par `--isolate-allow ip,…`.

Les connexions déjà établies sont **coupées aussi**. Prérequis : root, `nft`, droits `CAP_NET_ADMIN` ([Droits de l'agent](Agent-droits)).
L'agent **refuse** d'isoler s'il ne connaît pas l'adresse du serveur (il s'en couperait).

## Déclencher

- **Automatiquement**, après une alerte anti-ransomware, si l'option est activée pour l'hôte (désactivée par défaut).
- **À la main** : bouton **« Isoler maintenant »** dans *Radiographie → Normal et anomalies* (durée par défaut 900 s, confirmation
  demandée) ; bouton « Lever l'isolement » pour y mettre fin.
- Par l'API : `POST /api/hosts/:id/isolation` avec `{"action":"isolate","ttlSec":60,"confirm":true}` ; `release` pour lever ;
  `GET` pour l'état. La durée va de 60 s à 24 h.

## Levée

- **Automatique** à l'expiration de la durée choisie (900 s par défaut), et aussi **au démarrage de l'agent** si le minuteur a été perdu.
- **Manuelle** à tout moment.

## Ce qui a été validé

Sur un Raspberry Pi réel (Ubuntu 24.04), avec l'agent 1.0.0 :

| Essai | Résultat |
|---|---|
| Isolement par l'API (60 s) | ✅ table posée, internet et DNS coupés, Corvus local joignable, statut « isolé » |
| Joignabilité Tailscale pendant l'isolement (VPN actif) | ✅ le `tailscale ping` de l'iPhone répond 3 fois sur 3 (lien direct) |
| Bouton « Isoler maintenant » de l'interface | ✅ table posée au clic, retirée au clic sur « Lever » |
| Levée automatique (60 s) | ✅ table retirée 65,5 s après la demande (≈ 5 s de latence de l'agent), internet rétabli, statut « non isolé » |

## Ce qui n'est pas validé

- La levée automatique avec la **durée par défaut de 15 minutes** depuis l'interface (le mécanisme est le même, seule la durée change).
- Une liaison Tailscale **relayée (DERP)**.
- Un hôte **distant** (seul le Pi qui héberge Corvus a été essayé).

## Précautions

- **Testez d'abord sur un hôte non critique**, avec une **durée courte** (60 s).
- Gardez un **accès console** de secours.
- Un filet de sécurité simple, avant un essai : `sudo systemd-run --unit corvus-secours --on-active=120 nft delete table inet corvus_isolate`
  supprime la table au bout de 2 minutes quoi qu'il arrive.
- En cas de blocage, la commande de levée à la main est : `sudo nft delete table inet corvus_isolate`.
