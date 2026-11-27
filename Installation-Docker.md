# Installation avec Docker

Image **multi-architecture** (amd64 et arm64), utilisateur non-root, système de fichiers en lecture seule, volume `/data`.
Chaque [release](Releases-et-paquets) publie l'image dans le registre de GitHub.

```bash
docker run -d --name corvus --restart unless-stopped --network host -v corvus-data:/data \
  -e TZ=Europe/Paris -e CORVUS_MASTER_PASSPHRASE='une longue phrase unique' \
  ghcr.io/spp4tme/corvus:latest        # ou une version précise : ghcr.io/spp4tme/corvus:1.1.0
docker exec corvus node server/cli.js token               # afficher le token d'accès
sudo tailscale serve --bg --https=443 http://127.0.0.1:7680
```

> Si `docker pull` répond « denied » ou « not found » : la page *Packages* du dépôt doit être en visibilité **Public**
> (Package settings → Danger Zone → Change visibility), ce que GitHub ne fait pas tout seul pour un premier paquet.

> **Définissez `CORVUS_MASTER_PASSPHRASE`** (ci-dessus) : sans elle, le volume `/data` contient la clé qui déchiffre les secrets de vos hôtes. Un bandeau
> d'avertissement s'affiche aux administrateurs tant qu'elle manque.

## Avec Compose

```bash
docker compose up -d --build
docker compose exec corvus node server/cli.js token
sudo tailscale serve --bg --https=443 http://127.0.0.1:7680
```

`docker-compose.yml` utilise `network_mode: host`. Le conteneur écoute donc sur `127.0.0.1:7680` **de l'hôte** et joint le tailnet
via le Tailscale de l'hôte. Rien n'est publié sur le LAN.

## Construire pour les deux architectures

Par exemple pour un registre privé :

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t corvus:latest .
```

## Particularités du conteneur

- Le CLI `tailscale` est **absent** de l'image : l'import « Tailscale » et l'autorisation automatique de l'origine MagicDNS ne
  fonctionnent pas. Définissez `CORVUS_ALLOWED_ORIGINS=https://<machine>.<tailnet>.ts.net` dans `docker-compose.yml`.
- Les données sont dans le volume `/data` : sauvegardez-le (ou utilisez la [sauvegarde chiffrée](Stockage-et-sauvegardes)).
- Le bouton « Redémarrer » de Corvus fonctionne sous Docker grâce à `--restart unless-stopped`.
- L'image est contrôlée par l'intégration continue : elle se construit et répond sur `/api/health`.

## Ce qui est validé

Le contenu de l'image 0.2.1 a été vérifié en l'extrayant et en la lançant dans un chroot (Docker n'est pas installé sur le Raspberry
Pi de test). Un vrai `docker run` (volume `/data`, `HEALTHCHECK`) reste à valider : voir [Limites connues](Limites-connues).
