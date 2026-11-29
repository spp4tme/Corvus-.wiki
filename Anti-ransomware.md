# Anti-ransomware (agent requis)

<p align="center"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/alertes-ransomware.png" alt="Alertes anti-ransomware" width="760"></p>

L'agent combine deux détecteurs, des règles simples, **sans IA**.

## 1. Fichiers pièges

Lancez l'agent avec `--canary /home/vous/Documents` : il crée des fichiers `!corvus-leurre-*.{xlsx,docx,txt}` (jamais écrasés s'ils
existent) et les ajoute à la surveillance. **Toute modification ou suppression** d'un fichier piège déclenche une alerte critique
(`canary.touched`). Dans ce mode, le balayage a lieu toutes les 3 s au lieu de 10 s.

## 2. Rafales de fichiers chiffrés (entropie)

Pour chaque fichier changé, l'agent calcule l'**entropie de Shannon** des 64 premiers Ko. Est suspect :

- un fichier ordinaire (entropie < 6,5) devenu aléatoire (≥ 7,5) ;
- un nouveau fichier ≥ 1 Ko à entropie ≥ 7,5 (copie chiffrée « .locked »).

À partir de `--ransom-threshold N` fichiers suspects en 30 s (20 par défaut), l'agent émet `ransom.suspect` (puis se tait 5 minutes).

**Faux positifs possibles** : un dépôt massif d'archives (zip, jpg…) dans un dossier surveillé.

## Que fait Corvus ?

- une **alerte critique** (notification push et journal) ;
- il **nomme le processus** qui écrit le plus ;
- selon les **options par hôte, désactivées par défaut** :
  - **geler** cet écrivain (SIGSTOP) ;
  - **isoler l'hôte du réseau** : [Isolement réseau](Isolement-reseau).
- la restauration se fait ensuite par [Rembobiner](Rembobiner).

### Qui est « l'écrivain » ?

- Avec fanotify ([droits complets](Agent-droits)) : l'écrivain **exact**, même s'il est mort depuis.
- Sans : un **candidat estimé**, les 3 processus qui ont le plus écrit sur disque. Ce n'est **pas une preuve**.
- Un candidat n'est retenu que s'il a son dossier courant ou un fichier ouvert dans les dossiers touchés ; les démons critiques (bases de
  données, Docker, journal, cron) ne sont **jamais** proposés (correction issue d'un essai réel où le `checkpointer` de PostgreSQL avait
  été désigné à tort).
- **Démon critique** = nom connu **et** binaire dans un dossier système (`/usr`, `/bin`, `/sbin`, `/lib`). Un programme qui s'appelle
  simplement `postgres` depuis `/tmp` ou `/home` n'est pas protégé : un rançongiciel ne peut pas s'abriter en se renommant.
- **Deuxième barrière (version qui suivra la 1.3.1)** : si un démon critique est quand même désigné (ancien agent, erreur
  d'attribution), **le serveur refuse de le geler** (l'alerte l'indique : « gel automatique refusé ») et **l'agent refuse lui aussi**
  tout gel d'un démon critique. L'isolement réseau, lui, s'applique normalement.

## Essai sans risque

```bash
bash deploy/demo/fake-ransomware.sh prepare
bash deploy/demo/fake-ransomware.sh attack
```

Le script **refuse tout dossier autre que celui qu'il crée dans `/tmp`**. Il touche des fichiers pièges et « chiffre » de faux
documents : vous voyez les alertes, puis vous restaurez avec Rembobiner.

## Limites

- Les fichiers **> 512 Ko** sont détectés mais **pas restaurables**.
- Pas de protection contre un ransomware qui agit **hors** des dossiers surveillés.
- Un ransomware très lent (moins que le seuil sur 30 s) n'est repéré que par les fichiers pièges.
- Gardez un accès console de secours et testez d'abord sur un hôte non critique.
