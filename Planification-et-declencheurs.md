# Planification et déclencheurs

Trois façons de lancer un [playbook](Playbooks) **sans quelqu'un devant l'écran**. Toutes exigent que :
- l'**interrupteur général** de l'automatisation soit activé (sinon rien ne part, et les échéances passées pendant l'arrêt ne sont **pas rejouées**) ;
- le playbook soit marqué **`autoAutorise`** (faux par défaut ; l'éditeur demande une confirmation) ;
- le playbook ne soit **jamais « danger »** (risque calculé par le serveur).

Tout cela est revérifié **à chaque lancement** : un playbook modifié depuis, un hôte devenu Windows, un secret supprimé… et le lancement est refusé (et journalisé).
Toute la configuration est réservée aux **administrateurs**.

## Planification (cron)

Onglet **Planifications** : un playbook, une expression cron, un **fuseau horaire obligatoire** (aucune valeur par défaut : `Europe/Paris`, `UTC`…), des valeurs de paramètres, une fenêtre de maintenance facultative.

```json
{ "playbookId": "<identifiant>", "cron": "0 3 * * *", "tz": "Europe/Paris", "window": { "from": "02:00", "to": "05:00", "days": [1, 2, 3, 4, 5] }, "values": {} }
```

**Syntaxe** : 5 champs `minute heure jour-du-mois mois jour-de-semaine`. `*`, `5`, `1-5`, `*/15`, `10-50/10`, listes `1,15`, noms `JAN`…`DEC` et `MON`…`SUN` (dimanche = 0 ou 7),
raccourcis `@hourly @daily @weekly @monthly @yearly`. Si jour du mois **et** jour de semaine sont restreints, l'un **ou** l'autre suffit (comme cron). Refusés : secondes, `?`, `L`, `W`, `#`, plages inversées, valeurs hors bornes.

**Heure d'été / d'hiver** (testé avec Paris et New York) :
- une heure qui **n'existe pas** (passage à l'heure d'été) est **sautée** ce jour-là, jamais décalée ;
- une heure qui existe **deux fois** (retour à l'heure d'hiver) ne déclenche **qu'une fois**, à la première occurrence (donc `0 * * * *` ne tire qu'une seule fois « 02:00 » ce jour-là).

**Garde-fous** :
- **jamais de rattrapage** : après une panne, les occurrences manquées sont **abandonnées** (tolérance de 2 minutes de retard, au-delà : « manqué », une entrée de journal) ;
- pas plus d'**un déclenchement toutes les 5 minutes** (`* * * * *` est refusé) ;
- la prochaine échéance est recalculée **avant** de lancer (un plantage ne peut pas faire boucler) ;
- un playbook **déjà en cours** n'est pas relancé par-dessus (« déjà en cours ») ;
- **fenêtre de maintenance** : hors fenêtre, rien ne part (« hors fenêtre ») ; une fenêtre qui passe minuit compte pour le jour où elle **commence**.

## Alerte → playbook

Onglet **Alertes** : une **liste d'autorisations** explicite. Chaque ligne associe **un type d'alerte précis** à **un** playbook.

```json
{ "playbookId": "<identifiant>", "alertKind": "host-down", "minSeverity": "warn", "hostId": null, "maxRuns": 3, "windowMin": 60, "cooldownSec": 120 }
```

- Le type d'alerte est **exact** (pas de motif) ; gravité minimale `info`, `warn` ou `critical` ; `hostId` facultatif pour ne réagir qu'à un hôte.
- **Repos** (`cooldownSec`, 30 s à 1 h) : un second déclenchement trop rapproché est ignoré.
- **Coupe-circuit** : au-delà de `maxRuns` lancements en `windowMin` minutes, le déclencheur se **désactive tout seul**, une **alerte critique** est levée (« Coupe-circuit… ») et le journal le note. Il ne repart que quand un
  administrateur le **réactive** explicitement (cela remet le compteur à zéro).
- **Aucune boucle** : les alertes `playbook-…` (dont `playbook-failed`) et `automation-…` ne peuvent **pas** déclencher de playbook ; un playbook qui échoue ne peut donc jamais en relancer un autre.

## Webhook entrant

Onglet **Webhooks** : à la création, Corvus montre **une seule fois** un **jeton** `cvu_hk_…` et un **secret** de signature `cvs_…`. Le jeton est limité à **un** playbook ; seule son empreinte est conservée.

```bash
BODY='{"values":{"service":"nginx"}}'
TS=$(date +%s)
SIG=$(printf '%s.%s' "$TS" "$BODY" | openssl dgst -sha256 -hmac "$SECRET" -hex | sed 's/^.* //')
curl -X POST https://corvus.exemple.ts.net/api/hooks/run \
  -H "Authorization: Bearer $TOKEN" -H "X-Corvus-Timestamp: $TS" -H "X-Corvus-Signature: sha256=$SIG" \
  -H 'Content-Type: application/json' --data "$BODY"
```

- Signature : `HMAC-SHA256(secret, "<horodatage>.<corps exact>")`. Horodatage à **± 5 minutes**. Une signature valide ne sert **qu'une fois** (**rejeu refusé**).
- Le corps ne peut contenir que `{"values": {…}}` (8 Ko au plus), validé comme un lancement manuel. Il **ne peut pas** désigner un autre playbook.
- **Toute erreur d'authentification donne la même réponse `401`** (jeton inconnu, signature fausse, corps modifié, horodatage, webhook désactivé…) : aucun indice pour un attaquant.
- Limites : **30 requêtes par minute et par IP**, **6 par minute et par jeton** (`429` + `Retry-After`), plus le limiteur d'échecs d'authentification (10 par IP). Le journal ne note qu'**un** refus par minute et par IP.
- Désactiver ou supprimer un webhook l'invalide aussitôt.

## Webhook sortant (n8n…)

Onglet **Webhook sortant** : une URL (définie par un **administrateur** seulement), les évènements (`succeeded`, `failed`, `cancelled`). À la fin d'un playbook, Corvus envoie un `POST` JSON **minimal**
(`event`, `runId`, nom du playbook, statut, déclencheur, nombre d'hôtes) signé avec les mêmes en-têtes que ci-dessus. **Jamais** de sortie de commande ni de paramètre.

- `http://` ou `https://`, **sans identifiants** dans l'URL ; adresses **lien-local** (dont les métadonnées cloud `169.254.…`), non spécifiée et multicast **refusées**, y compris après résolution du nom.
  Les adresses privées et la boucle locale sont permises (n8n sur votre tailnet).
- **Aucune redirection suivie**, délai de 5 s, corps de 2 Ko au plus. Un échec est journalisé (au plus une fois par minute) et **ne change jamais** le résultat du playbook.
- Le secret de signature est montré **une fois** ; `rotateSecret: true` en génère un nouveau.

## Alertes que Corvus lève

`playbook-failed` (un playbook a échoué ou dépassé son délai) et `automation-circuit-breaker` (coupe-circuit). Elles suivent le même chemin que les autres alertes ([Notifications](Notifications)).

## Ce qui est validé, et ce qui ne l'est pas

Testé : cron (syntaxe, transitions de Paris et de New York), planificateur avec horloge simulée (pas de rattrapage, fenêtres, chevauchement, interrupteur), déclencheurs d'alerte (repos, coupe-circuit, aucune boucle,
inondation de 200 alertes), webhook entrant en **HTTP réel** (signature, rejeu, refus uniformes, limites), webhook sortant contre un **serveur HTTP local** (signature, pas de redirection). **Pas essayé** : appel à travers
Tailscale Serve / HTTPS, **n8n réel**, fuseaux à décalage de 30 minutes ou de l'hémisphère sud, et un lancement planifié sur un vrai hôte.
