# Rembobiner un hôte (agent requis)

<p align="center"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/rembobiner.png" alt="Rembobiner" width="760"></p>

**Rembobiner** garde l'historique des fichiers surveillés d'un hôte et permet d'y **revenir à un instant précis**.

## Ce qui est surveillé

L'agent surveille `/etc` et les crontabs par défaut (option `--watch dossier1,dossier2` pour en ajouter), ainsi que :

- les **ports en écoute** ;
- les **services systemd** ;
- les **paquets** (journal dpkg).

Détection : **balayage toutes les 10 s** (date, taille, inode ; empreinte SHA-256 seulement si le fichier a changé). Avec les
[droits complets](Agent-droits), **fanotify** déclenche un balayage immédiat à chaque écriture et désigne l'écrivain exact.

## Où va l'historique

Chaque version de fichier (≤ 512 Ko) est copiée, **chiffrée**, sur le serveur Corvus : un ransomware sur l'hôte **ne peut pas toucher
l'historique**. Conservation : `RETENTION_REWIND_DAYS` (90 jours). L'intégrité de chaque version est vérifiée (empreinte recalculée
côté serveur).

## Utiliser Rembobiner

1. Ouvrez l'hôte, onglet **Rembobiner**.
2. Déplacez le **curseur de temps** : Corvus montre ce qu'un retour à cet instant changerait, avec un **diff coloré**.
3. Cochez les fichiers à restaurer.
4. **Restaurer** : une confirmation explicite est demandée.

Garanties :

- **Jamais automatique** : rien n'est restauré sans votre confirmation.
- Il faut être **administrateur de l'hôte**.
- La restauration est **journalisée** (journal chaîné) et **annulable** : avant d'agir, l'agent fait un balayage, donc l'état actuel est
  lui-même dans l'historique.
- L'agent valide tout : chemin absolu et normalisé, sous un dossier surveillé, parent et cible non symboliques, jamais un fichier secret ;
  l'empreinte du contenu reçu doit correspondre ; écriture atomique (fichier temporaire puis renommage).

## Fichiers secrets

`/etc/shadow*`, clés SSH d'hôte, `*.key`, `/etc/ssl/private`… : leur modification est **détectée** (empreinte), mais leur contenu n'est
**jamais copié** et ils ne sont **pas restaurables**.

## Limites

- Pas de temps réel au-delà de 10 s sans les droits complets : un fichier modifié puis remis à l'identique entre deux balayages passe
  inaperçu.
- Les fichiers **> 512 Ko** sont suivis sans contenu : détectés, mais pas restaurables.
- Si l'agent est **hors ligne** pendant qu'un fichier change deux fois, seule la dernière version est connue.
- Pas de restauration de dossiers entiers « d'un coup » : la liste des différences est calculée, puis vous cochez les fichiers.

## Après une attaque

Pour un ransomware : l'[anti-ransomware](Anti-ransomware) alerte, puis **Rembobiner** remet les fichiers en place. Une démonstration
complète (faux ransomware, alerte, restauration) a été validée sur un Raspberry Pi.
