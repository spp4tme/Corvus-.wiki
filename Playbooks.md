# Playbooks

Un **playbook** est un script **nommé et versionné** que Corvus lance sur un ou plusieurs de vos hôtes : à la main, sur [planning ou sur déclencheur](Planification-et-declencheurs).
Il s'exécute **sur l'hôte cible, par SSH** (jamais dans le processus Corvus) et pour des hôtes **POSIX** (Linux, macOS…).

> **L'automatisation est désactivée par défaut.** Tant qu'un administrateur n'a pas activé l'**interrupteur général** (écran *Playbooks*), **rien ne se lance** : ni à la main, ni sur
> planning, alerte ou webhook. Pourquoi : c'est le seul endroit de Corvus où des commandes partent vers vos machines sans que personne ne regarde. Voir [Sécurité](Securite#automatisation-playbooks-13).

Écran **Playbooks** (menu *Plus*). Un lecteur n'y voit que l'historique.

## Premier playbook

1. Écran **Playbooks → Activer l'automatisation** (administrateur ; une confirmation vous explique ce que cela autorise).
2. **Nouveau playbook**. L'éditeur est un texte JSON **validé en direct** par le serveur (mêmes règles qu'à l'enregistrement ; rien n'est écrit tant que vous ne cliquez pas sur *Créer*).
   La liste *Ajouter un hôte cible…* grise les hôtes indisponibles en expliquant pourquoi (Windows, « agent seul »).
3. **Lancer** : formulaire des paramètres, niveau de risque, confirmation si nécessaire.

```json
{
  "name": "Redémarrer un service",
  "description": "Redémarre nginx ou ssh puis vérifie son état",
  "params": [{ "name": "service", "type": "choice", "choices": ["nginx", "ssh"] }],
  "steps": [
    { "name": "Redémarrer", "run": "sudo systemctl restart {{service}}", "timeoutSec": 60 },
    { "name": "Vérifier", "run": "systemctl is-active {{service}}" }
  ],
  "targets": { "hostIds": ["<identifiant de l'hôte>"], "groups": [] },
  "strategy": { "hosts": "sequential", "maxParallel": 3 },
  "autoAutorise": false
}
```

## Les étapes

| Forme | Effet |
|---|---|
| `{ "run": "commande" }` | une commande POSIX (`sh -c`), délai `timeoutSec` (1 à 3600 s, 300 par défaut), `continueOnError` (faux par défaut) |
| `{ "parallel": [ {run}, {run}, … ] }` | 2 à 8 commandes **en même temps** sur le même hôte (2 au plus simultanément par hôte) |
| `{ "agent": { "action": "xray.live" } }` | une **action nommée de l'agent** : `xray.live`, `net.status`, `net.release`, `net.isolate`, `preview.run`. Un playbook **ne peut pas en créer** de nouvelle ; les capacités **annoncées** par l'agent sont respectées (sinon l'étape est en erreur avec la raison, rien n'est envoyé) |

- **Plusieurs hôtes** : `strategy.hosts` vaut `sequential` (défaut : on **s'arrête au premier hôte en échec**, comme un déploiement « en rouleau ») ou `parallel` (jusqu'à `maxParallel` hôtes à la fois).
- Un échec saute la suite (statut *sauté*), sauf `continueOnError`. **Pas de reprise automatique** : un échec n'est jamais rejoué tout seul (`resume` doit rester faux).
- Bornes : 50 commandes, 8 192 caractères par commande, 20 paramètres, 200 hôtes, 64 Ko de sortie conservés par commande et par hôte (1 Mo lus), 1 h pour tout un lancement,
  **un seul lancement actif par playbook**, 3 lancements simultanés au total.

## Paramètres

Types : `string` (longueur bornée), `int` (bornes), `choice` (liste), `host` (un des hôtes cibles), `path` (chemin absolu ou `~/…`, sans `..`). Valeurs validées côté serveur ; inconnues, manquantes ou hors bornes : refusées **avant** toute exécution.

Un paramètre s'écrit `{{nom}}` **tout nu** : Corvus le remplace par sa valeur **entre quotes POSIX**. Conséquence : un modèle qui place un paramètre **entre guillemets, dans un backtick, un commentaire ou avec un heredoc est refusé**
(sinon une valeur hostile pourrait sortir de ses quotes). Testé avec 18 valeurs hostiles exécutées dans un vrai shell.

## Secrets

Onglet **Secrets** (administrateur) : un nom (`MAJUSCULES_ET_CHIFFRES`) et une valeur (6 à 512 caractères, une ligne), stockée **chiffrée**. Dans une commande : `{{secret.NOM}}`.

- La valeur voyage sur l'**entrée standard** de la connexion SSH : **jamais dans la ligne de commande** (donc jamais dans `ps` sur l'hôte).
- Elle est **masquée** dans toute sortie (brute, entre quotes, JSON, URL, base64, hexadécimal) avant d'être conservée, et n'apparaît jamais dans le journal, la base, les alertes ni les réponses de l'API.
- **Règle de sécurité (audit 1.3)** : une commande qui utilise un secret **n'accepte aucun paramètre libre** (`string`, `path`, `host`). Sinon, celui qui lance le playbook pourrait choisir où le secret est envoyé
  (`curl -H {{secret.TOKEN}} {{url}}`). Les paramètres bornés d'avance (`choice`, `int`) restent possibles ; sinon, mettez le paramètre libre dans **une autre commande**.
- Limite : le masquage reconnaît des formes courantes, pas une commande qui **encode elle-même** le secret autrement (rot13, découpage…).

## Risque, confirmation, prévisualisation

Le niveau de risque est **calculé par le serveur** à partir des commandes (jamais déclaré par l'auteur) : *sans risque*, *prudence*, *danger* (`rm -rf`, `sudo`, arrêt d'un service, isolement réseau…).

- *Prudence* et *danger* : **confirmation explicite** (`confirm: true`) à chaque lancement manuel.
- *Danger* : en plus, une **prévisualisation** (`dry: true`) faite dans les 15 minutes par le même compte avec les mêmes paramètres, **quand l'agent d'un hôte en propose une**. Elle n'exécute **rien** :
  elle affiche les commandes rendues, leur analyse de risque et, si l'agent le permet, le résultat du bac à sable.
- Un playbook *danger* ne se lance **jamais automatiquement**.

## Qui peut quoi

| | lecteur | opérateur | administrateur |
|---|---|---|---|
| Voir l'historique et les sorties | des hôtes qu'il voit | idem | tout |
| Lire un playbook | non | ceux dont **tous** les hôtes lui sont accordés (opérateur) | tout |
| Lancer, annuler son lancement | non | idem (sinon **404**, il ne le voit même pas) | tout |
| Arrêt d'urgence | non | **oui** (il n'exécute rien) | oui |
| Créer, modifier, supprimer, versions, secrets, planifications, déclencheurs, webhooks, interrupteur | non | non | oui |

Un playbook **n'élève jamais les droits** : la liste des hôtes visés est fixée par l'administrateur, et l'opérateur doit avoir le droit *opérateur* sur chacun d'eux au moment du lancement.

## Hôtes Windows et « agent seul »

Les commandes sont POSIX : un playbook **ne cible pas** un hôte Windows (refus **à la création et à chaque exécution** : l'OS d'un hôte peut changer). Un hôte [« agent seul »](Agent-installation#hôte-agent-seul-sans-ssh)
n'a aucun accès SSH : refusé pour des commandes, accepté pour des étapes d'agent. L'interface les grise avec l'explication.

## Versions

Chaque modification crée une version (qui, quand, risque). On compare deux versions et on peut **revenir** à une ancienne : cela crée une **nouvelle** version, l'historique n'est jamais réécrit.
La suppression d'un playbook conserve l'historique des exécutions.

## Historique et état en direct

Chaque lancement garde, **par hôte et par commande**, son statut, son code de sortie et sa sortie (masquée, bornée), y compris les commandes **sautées ou annulées**. L'état en direct passe par un **WebSocket
authentifié** (aucune sortie n'y circule, et chaque compte ne reçoit que les évènements des hôtes qu'il voit). La sortie est affichée comme **texte**, jamais interprétée.
Le journal d'audit enregistre qui / quoi / où / résultat, **jamais** le contenu des sorties ni de secret.

## Exemples

**Mettre à jour les paquets d'un parc, un hôte après l'autre** (s'arrête au premier échec) :
```json
{ "name": "Mises à jour", "steps": [{ "run": "sudo apt-get update && sudo apt-get -y upgrade", "timeoutSec": 900 }],
  "targets": { "groups": ["serveurs"] }, "strategy": { "hosts": "sequential" } }
```

**Sauvegarde nocturne avec un secret** (le secret n'est pas combiné à un paramètre libre) :
```json
{ "name": "Sauvegarde base", "steps": [{ "run": "PGPASSWORD={{secret.DB_PASS}} pg_dump -U app app | gzip > ~/backup.sql.gz" }],
  "targets": { "hostIds": ["<hôte>"] }, "autoAutorise": true }
```

**Vérifier l'état avec l'agent, puis agir** : `{ "agent": { "action": "xray.live" } }` suivi d'une étape `run`.

## Playbooks de correction (posture, 1.4)

Les [corrections guidées](Audit-de-posture) passent par ce moteur : leurs playbooks sont **fabriqués par Corvus** à partir d'un catalogue fermé (jamais d'un texte libre), nommés « Posture-fix … » et **réservés** : la route générique `/api/automation/playbooks/:id/run` refuse de les lancer (pour tout le monde), car il leur manquerait la confirmation renforcée (nom de l'hôte retapé), l'exigence « administrateur de l'hôte » et la vérification de l'accès par une nouvelle connexion. Ils ne sont jamais `autoAutorise`.

## Ce qui est validé, et ce qui ne l'est pas

Validé par des tests : validation, injection (vrai shell), masquage, exécuteur (délai, annulation, sortie géante, concurrence) contre le **faux sshd** (qui lance un vrai `bash`), droits (4 rôles, hôte non accordé,
variantes de casse), interface dans un vrai navigateur, WebSocket. **Pas validé** : exécution sur un vrai hôte Linux ou un Raspberry Pi par un vrai OpenSSH ; prévisualisation « danger » avec un vrai agent
(testée avec un agent simulé). Voir [Limites connues](Limites-connues).
