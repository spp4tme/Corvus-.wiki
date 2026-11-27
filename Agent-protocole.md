# Protocole Corvus ↔ agent (version 1)

Résumé du protocole. La référence complète et à jour est [`docs/protocole-agent.md`](https://github.com/spp4tme/Corvus-/blob/main/docs/protocole-agent.md)
dans le dépôt ; le code est dans `server/lib/agents.js` (serveur), `agent/src/protocol.rs` et `agent/src/main.rs` (agent).

L'agent **se connecte à Corvus** (aucun port ouvert sur l'hôte). Corvus **ne peut lui envoyer aucune commande shell** : seulement des
*actions nommées et validées*.

## Enveloppe

Tous les messages sont du JSON texte sur un WebSocket :

```json
{ "v": 1, "id": "chaîne unique", "type": "…", "ts": 1760000000000, "body": { } }
```

Un message d'une autre version ferme la connexion (code 4001).

## Enrôlement (une seule fois, HTTPS)

1. Un administrateur crée un jeton : `POST /api/agents/enrollments {hostId}` → `{token, expiresAt}`. Il est aléatoire (256 bits),
   **valable 15 minutes, à usage unique** ; seul son SHA-256 est stocké.
2. Sur l'hôte : `corvus-agent enroll --server https://… --token …`. L'agent **génère sa paire Ed25519** ; la clé privée ne quitte jamais
   l'hôte (`identity.json`, mode 0600).
3. `POST /api/agent/enroll` → `{agentId, serverPublicKey, hostId, protocol}`. L'agent **mémorise la clé publique de Corvus** : c'est ce
   qui lui permet ensuite de reconnaître le vrai serveur.

## Connexion et authentification mutuelle (`wss://…/agent`)

| Sens | Type | Corps |
|---|---|---|
| S → A | `hello` | `{challenge, protocol}` : 32 octets aléatoires |
| A → S | `auth` | `{agentId, signature, challenge}` : signature du défi du serveur + défi de l'agent |
| S → A | `auth_ok` | `{signature, lastSeq}` |
| A → S | `hello_agent` | `{version, capabilities}` |

Le texte signé est `corvus-agent-v1|<rôle>|<défi>`, avec `rôle = agent` ou `server` : une signature de l'un ne peut pas être rejouée comme
celle de l'autre. **L'agent vérifie la signature du serveur** et se déconnecte si elle est invalide. Le serveur répond de la même façon à
un agent inconnu et à une mauvaise signature (il ne révèle pas quels agents existent). Une requête avec un en-tête `Origin` (donc venant
d'une page web) est refusée. Délai pour s'authentifier : 10 s. Une seule connexion par agent (la nouvelle remplace l'ancienne, code 4002) ;
un agent révoqué est déconnecté (4003).

## Messages de l'agent

| Type | Effet |
|---|---|
| `events` (≤ 500) | Stockés, **idempotents** (`UNIQUE (agent, seq)`) ; réponse `ack {upTo}` |
| `metrics` (≤ 200) | Écrites dans les mêmes séries que la supervision SSH |
| `ping` | Réponse `pong` |
| `version {sha256, data}` | Contenu d'un fichier (≤ 512 Ko) ; le serveur recalcule l'empreinte et refuse si elle diffère |
| `action_result` | Réponse à une action |

L'agent garde chaque événement dans son **tampon SQLite local** jusqu'à l'`ack` : après une coupure, il renvoie ce qui n'est pas confirmé.
Les métriques ne sont pas mises en tampon.

## Événements

| Famille | Types |
|---|---|
| Fichiers | `file.baseline`, `file.created`, `file.modified`, `file.meta`, `file.deleted` |
| Ports et services | `port.snapshot\|open\|close`, `service.snapshot\|changed\|gone`, `pkg.change` |
| Processus | `proc.snapshot`, `proc.start`, `proc.exit`, `proc.burst` |
| Connexions | `conn.snapshot\|open\|close` |
| Défense | `ransom.suspect`, `canary.touched`, `action.done` |

## Actions nommées

| Action | Rôle | Droits |
|---|---|---|
| `file.restore`, `file.remove` | Rembobiner | écriture dans les dossiers surveillés |
| `preview.run`, `preview.apply` | Prévisualiser | root + `--allow-preview` |
| `xray.live` | Lecture de la radiographie | aucun |
| `proc.freeze`, `proc.thaw`, `proc.kill` | Gel, dégel, arrêt | `CAP_KILL` |
| `net.isolate`, `net.release`, `net.status` | Isolement réseau | `CAP_NET_ADMIN`, `nft` |

L'agent valide chaque argument (chemins absolus et normalisés, empreintes, pid et `start`, durées…). Il n'existe **aucune** action qui
exécute une commande arbitraire.

## Capacités annoncées

`fanotify`, `procEvents`, `ebpf: false`, et la liste des actions disponibles (`capabilities.actions`), qui dépend des droits.

## Limites

- Pas de temps réel au-delà de 10 s sans fanotify ; fichiers > 512 Ko suivis sans contenu.
- Pas de TLS propre à Corvus : la confidentialité vient de Tailscale (WireGuard) et de `tailscale serve`. Les signatures Ed25519
  garantissent l'**authenticité**, pas le secret sur un réseau en clair : n'utilisez `http://` qu'en local.
