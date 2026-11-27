# Mise à jour et désinstallation

Vos données (`/var/lib/corvus`, ou le dossier `CORVUS_STORAGE`) ne sont jamais touchées par une mise à jour. **Faites une
[sauvegarde chiffrée](Stockage-et-sauvegardes) avant** si l'hôte est important.

## Linux, depuis git

```bash
cd ~/corvus && git pull && sudo ./deploy/install-linux.sh      # mise à jour (données conservées)
```

## Linux, depuis une release

```bash
curl -fLO https://github.com/spp4tme/Corvus-/releases/download/v<version>/corvus-<version>.tar.gz
curl -fLO https://github.com/spp4tme/Corvus-/releases/download/v<version>/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
tar xzf corvus-<version>.tar.gz && cd corvus-<version> && sudo ./deploy/install-linux.sh
```

## Docker

```bash
docker pull ghcr.io/spp4tme/corvus:latest
docker rm -f corvus
docker run -d --name corvus --restart unless-stopped --network host -v corvus-data:/data -e TZ=Europe/Paris ghcr.io/spp4tme/corvus:latest
```

Avec Compose : `docker compose pull && docker compose up -d` (ou `up -d --build` si vous construisez vous-même).

## Windows

Mettez à jour le dossier (`git pull`), puis relancez `deploy\windows\install-windows.ps1`.

## Mettre à jour les agents

Le script d'installation de l'agent télécharge **la version qui correspond à votre Corvus**. Pour mettre un agent à jour, relancez la
commande de l'écran *Agents* avec un nouveau jeton, ou remplacez le binaire à la main :

```bash
V=1.1.0; A=$(uname -m)
curl -fLO https://github.com/spp4tme/Corvus-/releases/download/v$V/corvus-agent-$V-linux-$A
curl -fLO https://github.com/spp4tme/Corvus-/releases/download/v$V/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
sudo install -m 755 corvus-agent-$V-linux-$A /usr/local/bin/corvus-agent.new && sudo mv /usr/local/bin/corvus-agent.new /usr/local/bin/corvus-agent
sudo systemctl restart corvus-agent
```

Le protocole de l'agent reste compatible entre les versions 0.2.x, 1.0.x et 1.1.x. **Mettez l'agent à jour avec Corvus** : la 1.1.0 embarque un SQLite corrigé (RUSTSEC-2026-0459). L'agent garde un tampon local : rien n'est perdu pendant le
redémarrage.

## Désinstaller

```bash
sudo ./deploy/install-linux.sh --uninstall            # retire service et code, garde les données
sudo ./deploy/install-linux.sh --uninstall --purge    # … et supprime aussi les données
```

Agent : `sudo systemctl disable --now corvus-agent`, puis supprimez `/usr/local/bin/corvus-agent`, l'unité
`/etc/systemd/system/corvus-agent.service` et son dossier `corvus-agent.service.d`. Révoquez ensuite l'agent dans l'écran *Agents* de Corvus.

Windows : `deploy\windows\install-windows.ps1 -Uninstall` (le dossier `data\` est conservé).
