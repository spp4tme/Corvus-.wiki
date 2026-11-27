# Claude Code

L'onglet **Claude** de la navigation (comme Hôtes, Terminal, Fichiers ; le bouton « Claude Code » de la fiche d'un hôte y mène) permet
de choisir un hôte, puis ouvre dans le **Terminal** un onglet qui lance `claude` sur cet hôte, **toujours dans tmux**. Si vous perdez le
réseau ou fermez l'application, Claude Code continue de tourner ; en rouvrant, vous reprenez la même session.

> Corvus lui-même ne contient aucune IA : il se contente de lancer l'outil Claude Code, que vous installez sur vos hôtes.

## Prérequis sur l'hôte

`tmux` et `claude` installés pour l'utilisateur SSH. Si l'un manque, Corvus n'ouvre pas de terminal : il affiche un message avec la
commande d'installation :

```bash
curl -fsSL https://claude.ai/install.sh | bash        # ou : npm install -g @anthropic-ai/claude-code
sudo apt install tmux
```

Le premier lancement de `claude` demande de vous connecter à votre compte.

## Comportement

- **La page Claude** affiche l'état de l'hôte (tmux, `claude` et sa version), les sessions actives avec **Reprendre** et **Tuer**
  (arrête la session tmux), et **Nouvelle session** avec un dossier de travail modifiable.
- **Sessions** : nommées `corvus-claude-<hôte>-<n>` (`<hôte>` = alias en minuscules, 20 caractères maximum). Reprise par
  `tmux new-session -A`. La liste vient de `tmux list-sessions` : elle montre aussi les sessions ouvertes depuis un autre appareil.
- **Fiche de l'hôte** : *dossier de projet par défaut* (vide = dossier personnel) et *commande* (`claude` par défaut ; par exemple
  `claude --continue` ou `claude --model opus`).
- **Mobile** : dans un onglet Claude, la barre de touches ajoute **⇧Tab** (changer de mode dans Claude Code) et **Entrée**.

## Sécurité

- La commande est **construite côté serveur** (`server/lib/claude.js`). Le navigateur n'envoie que le nom de session (forme
  `corvus-claude-…-<n>` validée) et un dossier ; il ne peut pas fournir de commande.
- La commande de l'hôte doit commencer par `claude`, avec des mots simples (lettres, chiffres et `. _ = : @ / + , -`) : ni guillemets,
  ni `; | & $ > <`, ni texte libre avec espaces.
- Le dossier est échappé pour le shell (`~` développé hors quotes) et vérifié (`test -d`) avant la création de la session.
- **`--dangerously-skip-permissions`** est accepté, mais : avertissement permanent dans la fiche de l'hôte et dans la liste des
  sessions, confirmation avant chaque **nouvelle** session, mention dans le journal. Avec cette option, Claude Code agit **sans demander
  de confirmation** : réservez-la à une machine ou un dossier jetable.
- Le journal enregistre `claude-open` (nouvelle ou reprise) et `claude-kill`.

## Limites

Ce module est testé contre un **faux** `tmux` et un **faux** `claude`. L'enchaînement réel (installation de `claude`, mode « sans
confirmation », comportement d'un vrai `tmux` à la perte de réseau) est à essayer sur un hôte. La liste des sessions suppose un `tmux`
récent (`list-sessions -F`). Une session Claude est une session tmux : un `claude` qui se termine ferme la session.
