# Partager vers Corvus

*Nouveau en 1.1.* Envoyez une photo ou un fichier **depuis le menu Partager** de votre appareil vers un hôte de votre choix.

| Plateforme | Comment |
|---|---|
| **Android** (Chrome, application Corvus installée) | menu **Partager → Corvus** |
| **Ordinateur** (Chrome ou Edge, application installée) | menu **Partager** du système, quand il existe |
| **iPhone / iPad** | **Safari ne permet pas** à une application web de recevoir un partage : utilisez le [Raccourci iPhone](Raccourci-iPhone) |

## Ce qui se passe

1. Le menu Partager envoie le fichier à Corvus (`POST /share-target`, déclaré dans le manifeste de la PWA).
2. Le **service worker** garde le fichier **dans votre navigateur** (stockage temporaire), puis ouvre l'écran **Partager vers Corvus**.
3. Vous choisissez **l'hôte** et le **dossier** de destination. **Rien n'est envoyé avant ce choix.**
4. Après l'envoi, l'annulation ou 30 minutes, le fichier est **supprimé** du navigateur.

## Sécurité

- **Propre au compte** : chaque dépôt appartient au compte connecté. Un autre compte, sur le même navigateur, ne voit rien ; la
  **déconnexion efface** tout.
- **Aucun dépôt venu d'un autre site** : le service worker n'accepte que les requêtes du menu Partager du système ou de Corvus lui-même
  (`Sec-Fetch-Site: none` ou même origine). *Cette règle n'a pas encore été observée sur un vrai téléphone Android : voir
  [Limites connues](Limites-connues).*
- Au plus **20 fichiers** et **200 Mo** par partage ; les noms sont assainis (pas de chemin, pas de caractère de contrôle).
- L'envoi utilise l'API d'envoi existante : droits d'opérateur sur l'hôte, limite `MAX_UPLOAD_MB`, **jamais d'écrasement**, journal.
- Si vous n'êtes pas connecté au moment du partage, rien n'est gardé : connectez-vous puis repartagez.
- Du **texte ou une adresse** partagés deviennent un petit fichier `partage.txt`.

Si votre navigateur n'a pas encore la dernière version de l'application, l'écran indique « Mise à jour nécessaire » : fermez puis rouvrez
Corvus.
