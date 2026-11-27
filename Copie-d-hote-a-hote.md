# Copie d'hôte à hôte

*Nouveau en 1.1.* Copiez un **fichier ou un dossier** de l'hôte A vers l'hôte B depuis le gestionnaire de fichiers :
*Fichiers → ⋯ → « Copier vers un autre hôte… »*. Les données passent **en flux par Corvus** (lecture SFTP sur A, écriture SFTP sur B) :
rien n'est stocké sur le disque de Corvus et aucun shell n'est utilisé.

## Utiliser

1. Dans *Fichiers*, ouvrez le menu d'un fichier ou d'un dossier → **Copier vers un autre hôte…**
2. Choisissez l'hôte et le dossier de destination (il doit exister), éventuellement un nouveau nom.
3. **Copier** : une barre de progression apparaît ; **Annuler la copie** arrête tout.
4. Pour **remplacer** un fichier existant, cochez « Écraser… » : une confirmation explicite est demandée.

## Garanties

- **Droits** : *lecteur* sur la source **et** *opérateur* sur la destination, vérifiés tous les deux. Un hôte non accordé répond 404.
- **Jamais d'écrasement sans confirmation** (`confirm: true`) ; et **un dossier existant n'est jamais fusionné ni écrasé**.
- **Écriture atomique** : un fichier est écrit sous un nom temporaire (`.nom.corvus-….part`) puis renommé ; un dossier est construit dans un
  dossier temporaire puis renommé d'un coup. **Annulation ou échec : rien n'est laissé** sur la destination.
- **Liens symboliques jamais suivis** (ni recréés) : ils sont comptés comme « ignorés ». Une source qui est elle-même un lien est refusée.
- Une copie d'un dossier **dans lui-même** (même hôte) est refusée.
- **Journal** : source, destination, taille, résultat — jamais le contenu.

## Limites (réglables)

| Variable | Défaut | Rôle |
|---|---|---|
| `COPY_MAX_MB` | `2048` | taille totale maximale d'une copie |
| `COPY_MAX_FILES` | `5000` | nombre maximal de fichiers dans un dossier (profondeur maximale : 32 niveaux) |
| `COPY_MAX_MBPS` | `0` | débit maximal en Mo/s (0 = illimité), pour ne pas saturer la liaison Tailscale |

Au plus **2 copies simultanées par compte** (6 au total). Une copie n'est visible et annulable que par **son propriétaire**
(elle est oubliée 10 minutes après sa fin).

API : [`/api/fs/copy`](API#copie-dhôte-à-hôte). Voir aussi [Configuration](Configuration).
