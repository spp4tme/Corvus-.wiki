# Enregistrements de session et partage en direct

## Enregistrements

Chaque session de terminal est enregistrée (format asciicast) et se relit **comme une vidéo** :

- lecture / pause, vitesse de ×0,5 à ×8, saut des pauses ;
- barre de progression ;
- **recherche de texte** dans l'enregistrement.

Confidentialité :

- **Sortie seulement** : les frappes ne sont jamais enregistrées, donc les mots de passe tapés pour `sudo` non plus.
- Stockage **compressé et chiffré**, conservé 90 jours (`RETENTION_RECORDINGS_DAYS`).
- Un compte ne relit que **ses** sessions ; un administrateur voit toutes ; la relecture est **refusée** quand l'accès à l'hôte a été
  retiré ; chaque relecture est journalisée.
- Taille maximale : `RECORDING_MAX_MB` (50 Mo) ; au-delà, l'enregistrement s'arrête proprement.
- Désactivation : `RECORD_SESSIONS=0`.

## Partage en direct

Le **propriétaire** d'un terminal l'ouvre à un autre compte :

| Mode | Peut |
|---|---|
| **Spectateur** | Regarder seulement : ni clavier, ni redimensionnement, ni fermeture |
| **Co-pilote** | Taper aussi (rôle opérateur exigé) |

- Uniquement sur invitation du propriétaire, à un compte qui a accès à l'hôte.
- Le propriétaire retire l'accès quand il veut, effet immédiat.
- Tout est journalisé.

Voir aussi [Sécurité](Securite) et [Comptes et rôles](Comptes-et-roles).
