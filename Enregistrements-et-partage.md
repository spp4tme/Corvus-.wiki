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

## Recherche et export (1.1)

- **Dans une session** : le champ « Rechercher dans la sortie » renvoie les **instants** où le texte apparaît (avec un extrait) ; un clic saute à cet instant.
- **Dans toutes vos sessions** : le champ en haut de l'écran *Replays* cherche dans l'ensemble des sessions que vous avez le droit de relire
  (les plus récentes d'abord ; si la recherche est longue, Corvus s'arrête et indique qu'il faut affiner).
- **Exporter (.cast)** : télécharge l'enregistrement tel quel, au format asciicast v2, rejouable avec `asciinema play`.

Comment c'est fait : le serveur **déchiffre à la volée** (aucun index sur disque : un index serait un secret en clair), retire les séquences
d'échappement du terminal — **même coupées entre deux paquets** — puis cherche le texte tel quel (insensible à la casse, pas d'expression régulière).
La recherche est bornée en temps et en taille, paginée, et **la requête n'est jamais écrite dans le journal** ; la lecture, la recherche et l'export le sont.
Droits inchangés : on ne retrouve que **ses** sessions (l'administrateur toutes), sur un hôte qui reste accessible ; sinon `404`, comme pour une session inexistante.
API : [Enregistrements de session](API#enregistrements-de-session).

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
