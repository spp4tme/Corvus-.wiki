# Radiographie et empreinte du normal (agent requis)

<p align="center"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/radiographie.png" alt="Radiographie" width="380">&nbsp;<img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/empreinte.png" alt="Empreinte du normal" width="380"></p>

## Radiographie

L'écran **Radiographie** montre l'arbre des processus d'un hôte :

- **qui a lancé quoi**, avec la lignée (jusqu'à 8 ancêtres) ;
- la **session SSH d'origine** (« sshd: utilisateur@pts/0 » parmi les ancêtres) ;
- les **connexions sortantes** établies non locales.

Lecture de `/proc` toutes les **2 s** (processus) et **6 s** (connexions). Avec les [droits complets](Agent-droits), **fanotify** voit
aussi les programmes de moins de 2 s. Un processus est identifié sans ambiguïté par `(pid, start)`, malgré la réutilisation des pids.

### Geler, dégeler, arrêter

Trois actions sont possibles sur un processus, réservées à l'**administrateur de l'hôte** (l'agent est root ; depuis la 1.1), avec **confirmation** et trace dans le journal :

| Action | Signal |
|---|---|
| Geler | SIGSTOP |
| Dégeler | SIGCONT |
| Arrêter | SIGKILL |

L'agent **refuse** : un pid ≤ 1, un `start` qui ne correspond plus (pid réutilisé), un thread noyau, les processus protégés (`systemd`,
`sshd`, `tailscaled`, `corvus-agent`…), et l'agent lui-même ou ses ancêtres. Depuis la version qui suivra la 1.3.1, il refuse aussi de
**geler** un démon système critique (base de données, Docker, journal, cron… installé dans `/usr`, `/bin`, `/sbin` ou `/lib`) : figé, il
bloquerait tout le service. **Arrêter** reste possible.

## Empreinte du normal

Pendant `BEHAVIOR_LEARN_DAYS` jours (14 par défaut), Corvus apprend le **normal** de l'hôte :

- les **programmes** (binaire + utilisateur) ;
- les **destinations réseau** (par /24 et port) ;
- les **ports en écoute** ;
- l'activité **par heure**.

Ensuite, un élément **jamais vu** déclenche une alerte push et rejoint la liste **« À examiner »** ; **Autoriser** l'apprend.

Si l'élément apparaît pendant une **heure habituellement calme** (moins de 1 % de l'activité apprise), l'alerte est **critique** et, si
vous avez activé l'option pour l'hôte, le programme est **gelé** en attendant votre décision — sauf s'il s'agit d'un démon système
critique : le gel est alors refusé et noté dans le journal (`auto-freeze-refused`).

> **Règles et statistiques, aucune IA.**

L'empreinte se trouve dans *Radiographie → Normal et anomalies*.

## Limites

- Sans les droits complets, un processus vivant moins de 2 s n'est pas vu (pas d'eBPF).
- À l'`exec`, on connaît le programme mais **pas encore ses arguments**.
- Un nouvel hôte déclenche beaucoup d'alertes les premiers jours : laissez l'apprentissage se faire, puis triez « À examiner ».
