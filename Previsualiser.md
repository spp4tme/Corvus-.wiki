# Prévisualiser une commande (agent root requis)

<p align="center"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/previsualisation.png" alt="Prévisualisation d'une commande" width="760"></p>

Quand la [barre de commande](Barre-de-commande) détecte une commande risquée, le bouton **Prévisualiser** l'exécute dans un **bac à
sable OverlayFS** sur l'hôte :

- le système réel est en **lecture seule** ;
- la commande n'a **pas de réseau** ;
- ses capacités dangereuses sont retirées (`setpriv`) ;
- elle s'exécute dans de nouveaux espaces de noms (`unshare --mount --pid --net`).

Corvus montre ensuite ce qui **aurait changé** : fichiers créés, modifiés, supprimés, diff, sortie et code de sortie.

## Appliquer

**Appliquer** rejoue ce diff, **seulement si les fichiers d'origine n'ont pas bougé** entre-temps (l'empreinte de chacun est vérifiée).
Sinon : conflit, **rien n'est écrit**. L'application refuse tout chemin sous `/proc`, `/sys`, `/dev`, `/run`, le dossier de l'agent, ou non
normalisé. Une prévisualisation expire après 1 heure.

## Activation (désactivée par défaut)

- l'agent tourne en **root**, lancé avec `--allow-preview` ;
- et l'un des drop-ins systemd est installé : `corvus-agent-full.conf` (tous les droits) ou `corvus-agent-preview.conf` (seulement
  celui-ci) : voir [Droits de l'agent](Agent-droits).

L'option « root » dans la requête exige d'être administrateur de l'hôte. La commande et les identifiants arrivent à l'agent par variables
d'environnement, jamais dans le texte du script.

## Limites

- **Réseau, bases de données, services et processus lancés ne sont pas simulés.**
- La **suppression d'un dossier entier** est affichée mais pas appliquée.
- Sous **Ubuntu 24.04**, l'OverlayFS sans root est bloqué par AppArmor : d'où le passage par l'agent en root.
- La prévisualisation n'est pas une preuve d'innocuité : c'est une aide à la décision.
