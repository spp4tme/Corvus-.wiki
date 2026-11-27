# Stockage, rétention et sauvegardes

## La base SQLite

Toutes les données sont dans une base **SQLite** (`corvus.db`, mode WAL), via le module SQLite **intégré à Node.js** (≥ 22.13) :
aucune dépendance native. Au premier démarrage, les anciens fichiers JSON (`hosts.json`, `journal.jsonl`, `secrets.enc.json`…) sont
**migrés automatiquement** puis renommés en `*.migrated` (rien n'est supprimé).

## Un SSD externe sur Raspberry Pi

Placez les données lourdes sur un SSD plutôt que sur la carte SD :

```bash
sudo mkdir -p /mnt/ssd/corvus && sudo chown corvus:corvus /mnt/ssd/corvus && sudo chmod 700 /mnt/ssd/corvus
echo 'CORVUS_STORAGE=/mnt/ssd/corvus' | sudo tee -a /etc/corvus/corvus.env
sudo ./deploy/install-linux.sh   # autorise l'écriture sur le SSD (ReadWritePaths) et redémarre
```

Corvus refuse de démarrer si le dossier n'existe pas (disque non monté) : il ne crée jamais une base vide sur la carte SD à votre insu.
Un vrai SSD externe n'a pas encore été essayé : voir [Limites connues](Limites-connues).

## Espace disque

Corvus surveille l'espace libre toutes les 10 minutes et prévient par un bandeau, une notification push et le journal quand il passe
sous `CORVUS_MIN_FREE_MB`.

## Rétention

Une tâche horaire purge selon ces durées (réglables, voir [Configuration](Configuration)) :

| Donnée | Conservation |
|---|---|
| Métriques détaillées | 7 jours, puis agrégées par heure (min / moy / max) pendant 1 an |
| Enregistrements de session | 90 jours |
| Sauvegardes « annulables » (barre de commande) | 30 jours |
| Historique de l'agent (Rembobiner) | 90 jours |
| **Journal d'audit** | **jamais purgé** |

## Gros contenus

Enregistrements de session et copies de fichiers sont dans `<stockage>/blobs/` : compressés (brotli), puis chiffrés (AES-256-GCM, clé
du coffre), et **dédupliqués par empreinte**.

## Sauvegarde et restauration

*Réglages → Stockage et sauvegardes* :

- **Créer une sauvegarde** : un fichier `.cvbk` (base, enregistrements, token d'amorçage) chiffré par un mot de passe choisi à ce
  moment-là (10 caractères minimum), dans `<stockage>/backups/`. Téléchargeable pour la garder ailleurs.
- **Restaurer** (depuis la liste ou un fichier) : le fichier est déchiffré et vérifié (`integrity_check`), puis appliqué **au prochain
  démarrage**. L'état remplacé est conservé dans `<stockage>/pre-restore-<date>/`. Le bouton « Redémarrer » fonctionne sous systemd et
  Docker.
- Si une passphrase maître est utilisée, elle reste nécessaire après restauration.

Conseils : gardez au moins une sauvegarde **hors de la machine** (autre disque, autre hôte), et essayez une restauration de temps en
temps.
