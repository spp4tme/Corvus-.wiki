# Terminal sur mobile

Corvus est pensé d'abord pour le téléphone.

## Défiler l'historique

Glissez un doigt **vers le bas** sur le terminal pour remonter, **vers le haut** pour redescendre. Le geste est converti en molette de
souris :

- avec **tmux**, l'historique défile et la sortie du mode copie est automatique en bas ; les sessions tmux et Claude lancées par Corvus
  activent `mouse on` (pour une session existante : `tmux set -g mouse on`) ;
- sans tmux, c'est l'historique du terminal (xterm.js) qui défile.

La page ne bouge pas pendant le geste (`touch-action: none` dans la zone du terminal).

## Sélection et copie

Avec `mouse on`, tmux gère la souris. Sur ordinateur, **Maj + glisser** sélectionne comme avant ; la copie depuis tmux passe par
**OSC 52** (presse-papiers). Sans HTTPS, le presse-papiers passe par une boîte de saisie.

## La barre de touches

Elle reste au-dessus du clavier virtuel : Esc, Tab, Ctrl, Alt, flèches, `| ~ / -`, ^C, ^D, coller, copier, dictée. **Ctrl** et **Alt**
s'appliquent à la **touche suivante** (Ctrl puis `c` = ^C). Dans un onglet Claude, la barre ajoute **⇧Tab** et **Entrée**.
Un clavier Bluetooth fonctionne directement.

## Survivre aux coupures

- Les terminaux survivent aux coupures du navigateur pendant `TERM_GRACE_SEC` (5 minutes par défaut) ; la reconnexion WebSocket est
  automatique et reprend à l'octet près (tampon `TERM_BUFFER_KB`).
- Ils ne survivent **pas** à un redémarrage de Corvus ni à une coupure SSH. Seul **tmux** permet de retrouver la session dans ces cas :
  installez-le sur les hôtes cibles (`sudo apt install tmux`) et cochez « tmux » dans la fiche de l'hôte (`tmux new-session -A`).

## Dictée vocale

Dictée, commandes parlées et symboles via la Web Speech API : Chrome, Edge et Safari (pas Firefox). La reconnaissance peut passer par les
serveurs du navigateur.

## Coller du texte sur iOS

Les zones de saisie font 16 px et le double-tap est neutralisé pour éviter les zooms automatiques d'iOS.

<p align="center">
<img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/terminal.png" alt="Terminal" width="600">
</p>
