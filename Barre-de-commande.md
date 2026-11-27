# Barre de commande, annulation et suggestions

La **barre de commande** se trouve sous le terminal (désactivable dans les Réglages). Vous y tapez la commande ; elle est **analysée par
des règles** avant d'être envoyée au shell. Aucune IA.

<p align="center"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/commande-risquee.png" alt="Analyse d'une commande risquée" width="760"></p>

## Commande sans risque

Elle est envoyée directement.

## Commande à risque

`rm`, `mv`, `sed -i`, `chmod -R`, `> fichier`, écritures dans `/etc`, `systemctl stop`, `git push --force`, `curl | sh`… Les raisons
s'affichent, puis vous choisissez :

| Choix | Effet |
|---|---|
| **Exécuter avec annulation** | Les fichiers visés sont copiés (chiffrés) avant. Le bouton **« Annuler : … »** les remet exactement en place (contenu, droits, date) et retire ceux que la commande a créés. Conservation : 30 jours. |
| **Prévisualiser** *(avec l'agent)* | La commande s'exécute dans un bac à sable : voir [Prévisualiser](Previsualiser). |
| **Exécuter quand même** | Sans filet. |
| **Annuler** | Rien n'est envoyé. |

### Limites de l'annulation (affichées à chaque fois)

- Seuls les fichiers **déductibles des arguments** sont sauvegardés (pas ceux modifiés par un script).
- Pas de `sudo` (fichiers root) ni de `$( … )`.
- 200 Mo et 2 000 fichiers au plus.
- Réseau, services, paquets, bases de données et processus **ne s'annulent jamais**.

## Le dossier courant (OSC 7)

Pour les chemins relatifs, Corvus doit connaître le dossier courant du shell : il le lit dans la séquence **OSC 7**, émise par zsh et fish
avec la plupart des thèmes. Pour bash, ajoutez à `~/.bashrc` :

```bash
PROMPT_COMMAND='printf "\033]7;file://%s%s\033\\" "$HOSTNAME" "$PWD"'${PROMPT_COMMAND:+;$PROMPT_COMMAND}
```

Sans OSC 7, le mode annulable n'est proposé que pour des chemins absolus ou en `~/`.

## Suggestions (sans IA)

- l'historique de l'hôte, classé par **fréquence × récence** ;
- la complétion de chemins **par SFTP** ;
- la « **commande suivante** » apprise sur vos propres enchaînements (n-grammes).

## Routines

*Commandes → Routines* importe `~/.bash_history` ou `~/.zsh_history`, repère les suites de commandes répétées et en fait un bouton en un
clic.
