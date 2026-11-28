# Notifications « commande terminée »

Corvus surveille la sortie des terminaux et réagit à la séquence d'échappement **OSC 777**
(`ESC ] 777 ; notify ; <titre> ; <message> BEL`), qu'émettent aussi d'autres terminaux (urxvt, foot, Ghostty…). À chaque séquence reçue :

1. une entrée est ajoutée au **journal** ;
2. une **notification push** est envoyée à chaque appareil abonné (*Réglages → Notifications*).

Corvus envoie aussi des notifications pour : un hôte injoignable plus de 5 minutes, un manque d'espace disque, une alerte de
l'agent (élément inhabituel, fichier piège touché, rafale de fichiers chiffrés).

## Boutons dans la notification (1.1)

Une notification d'**alerte** peut proposer trois boutons ; le **serveur** décide lesquels, **pour votre compte** :

| Bouton | Affiché si… | Effet |
|---|---|---|
| **Ouvrir** | toujours | ouvre Corvus à l'écran concerné (Radiographie de l'hôte, terminal…) |
| **Acquitter** | l'alerte est ouverte et vous êtes au moins opérateur de l'hôte | acquitte l'alerte (droits vérifiés, journalisé) |
| **Isoler…** | l'alerte est **critique** et vous êtes administrateur de l'hôte | ouvre l'**écran de confirmation** d'isolement : **jamais d'isolement en un seul tap** |

Principes :

- le **push reste sans contenu** (rien d'autre n'est transmis au service de push) ; le service worker récupère le détail et la liste des boutons
  avec votre session (`GET /api/push/latest`) ;
- le service worker n'ouvre que des adresses internes, et seules les actions connues sont acceptées ;
- « Acquitter » utilise votre session (cookie `SameSite=Strict`) et l'en-tête anti-CSRF `X-Corvus: 1` ; un hôte qui ne vous est pas accordé répond 404 ;
- sur **iOS**, Safari n'affiche pas les boutons : toucher la notification ouvre l'application.

*Seule la logique est testée automatiquement ; l'affichage des boutons n'a pas été vérifié sur un vrai téléphone.*

## Prérequis

- Corvus accessible en **HTTPS** ([Tailscale et PWA](Tailscale-et-PWA)) : le push l'exige.
- **iPhone / iPad** : iOS ou iPadOS 16.4 ou plus, Corvus **installé sur l'écran d'accueil**, puis activation depuis l'application installée.
- **Android / ordinateur** : Chrome, Edge ou Firefox. Le serveur Corvus doit pouvoir joindre Internet pour contacter le service de push
  du navigateur.

## Envoyer une notification à la main

Ajoutez cette fonction dans le `~/.bashrc` (ou `~/.zshrc`) des machines cibles :

```bash
# Envoie une notification Corvus : notify "message" ["titre"]
notify() {
  local esc
  if [ -n "$TMUX" ]; then
    # tmux doit laisser passer la séquence (tmux ≥ 3.3 : set -g allow-passthrough on)
    printf '\033Ptmux;\033\033]777;notify;%s;%s\007\033\\' "${2:-$(hostname)}" "$1"
  else
    printf '\033]777;notify;%s;%s\007' "${2:-$(hostname)}" "$1"
  fi
}
```

Puis :

```bash
make -j4 && notify "Build terminé ✔" || notify "Build ÉCHOUÉ ✘"
apt full-upgrade -y; notify "Mise à jour terminée"
```

Avec tmux, ajoutez dans `~/.tmux.conf` :

```
set -g allow-passthrough on
```

## Notification automatique des commandes longues (bash)

Ce bloc notifie chaque commande qui a duré **plus de 30 secondes** :

```bash
# ~/.bashrc — notifications Corvus automatiques (≥ 30 s)
__corvus_t0=0
__corvus_cmd=''
__corvus_preexec() { [ -z "$__corvus_cmd" ] && { __corvus_t0=$SECONDS; __corvus_cmd=$BASH_COMMAND; }; }
__corvus_precmd() {
  local rc=$? dt=$((SECONDS - __corvus_t0))
  if [ -n "$__corvus_cmd" ] && [ "$dt" -ge 30 ]; then
    notify "$([ $rc -eq 0 ] && echo ✔ || echo "✘ ($rc)") ${__corvus_cmd:0:80} — ${dt}s" "$(hostname)"
  fi
  __corvus_cmd=''
}
trap '__corvus_preexec' DEBUG
PROMPT_COMMAND="__corvus_precmd${PROMPT_COMMAND:+;$PROMPT_COMMAND}"
```

Pour zsh, utilisez les hooks `preexec` et `precmd` (`autoload -Uz add-zsh-hook`) sur le même principe.

## Alertes de l'automatisation (1.3)

Deux alertes viennent des [playbooks](Playbooks) et suivent le même chemin que les autres (liste des alertes, notification) :
- **`playbook-failed`** : un playbook a échoué ou dépassé son délai ;
- **`automation-circuit-breaker`** (critique) : un [déclencheur d'alerte](Planification-et-declencheurs#alerte--playbook) a été **désactivé** par le coupe-circuit.

Elles ne peuvent **jamais** déclencher un playbook (aucune boucle). Un **webhook sortant** peut aussi prévenir n8n ou un autre outil de la fin d'un playbook.

## Limites

- Corvus ne voit que la sortie des terminaux qu'il gère : la session doit exister côté serveur. C'est le cas tant qu'un onglet est
  ouvert, puis pendant `TERM_GRACE_SEC` (5 minutes par défaut) après fermeture du navigateur. Pour une commande très longue avec le
  téléphone en veille, augmentez ce délai (par exemple `TERM_GRACE_SEC=86400`) ou utilisez tmux et rouvrez l'onglet.
- Le push **ne transporte aucun contenu** : le détail est récupéré par le service worker avec la session. Si la session du navigateur a
  expiré, la notification affiche un texte générique.
- Les notifications venant d'un terminal sont limitées à une toutes les 3 secondes par session.
- Apple refuse en 403 un contact VAPID en `localhost` : voir `CORVUS_VAPID_SUBJECT` dans [Configuration](Configuration).
