# Glossaire

| Terme | Signification |
|---|---|
| **Agent** | Petit programme Rust facultatif installé sur un hôte ; il se connecte vers Corvus et débloque la défense. [Vue d'ensemble](Agent-vue-d-ensemble) |
| **Anomalie** | Élément jamais vu pendant l'apprentissage de l'empreinte du normal (programme, destination, port). Elle rejoint « À examiner » |
| **Asciicast** | Format d'enregistrement de terminal utilisé pour les sessions |
| **Bac à sable** | Environnement isolé (OverlayFS, sans réseau, capacités retirées) où [Prévisualiser](Previsualiser) exécute une commande |
| **Barrière (seconde)** | Contrôle de droits refait dans chaque routeur, en plus du contrôle central : une route oubliée ne contourne rien |
| **Canary / fichier piège** | Faux fichier `!corvus-leurre-*` dont la modification signale une attaque |
| **Capabilities (CAP_*)** | Droits fins du noyau Linux, accordés à l'agent par le drop-in `full.conf` |
| **Co-pilote** | Mode de partage où un autre compte peut taper dans votre terminal |
| **Coffre** | Stockage chiffré des secrets (AES-256-GCM) |
| **Drop-in systemd** | Fichier qui complète une unité sans la remplacer (`corvus-agent.service.d/full.conf`) |
| **DERP** | Relais de Tailscale utilisé quand une liaison directe est impossible |
| **Empreinte du normal** | Apprentissage statistique de ce qui est habituel sur un hôte |
| **Enrôlement** | Association unique d'un agent à un hôte par un jeton à usage unique |
| **Entropie** | Mesure du caractère aléatoire d'un fichier ; élevée pour un fichier chiffré |
| **fanotify** | Interface du noyau Linux qui signale les accès aux fichiers et lance de programmes |
| **eBPF** | Technologie du noyau (non utilisée par Corvus pour l'instant) |
| **Funnel** | Fonction de Tailscale qui publie sur Internet : **à ne jamais utiliser** pour Corvus |
| **Hôte** | Une machine à laquelle Corvus se connecte (SSH) |
| **Isolement** | Coupure réseau d'un hôte, sauf Tailscale et Corvus. [Détails](Isolement-reseau) |
| **Journal chaîné** | Journal d'audit où chaque entrée contient l'empreinte de la précédente |
| **MagicDNS** | Noms automatiques de Tailscale (`machine.tailnet.ts.net`) |
| **nftables** | Pare-feu du noyau Linux utilisé pour l'isolement |
| **OSC 7 / 52 / 777** | Séquences d'échappement du terminal : dossier courant, presse-papiers, notification |
| **OverlayFS** | Système de fichiers superposé : lecture seule dessous, changements dessus |
| **Partager vers Corvus** | Envoi d'un fichier depuis le menu Partager du système (`share_target` de la PWA) ; indisponible sur iPhone |
| **Passkey** | Connexion sans mot de passe par l'appareil (WebAuthn) |
| **PWA** | Application web installable sur l'écran d'accueil |
| **Radiographie** | Vue des processus et des connexions d'un hôte |
| **Rembobiner** | Retour à l'état des fichiers surveillés à un instant donné. [Détails](Rembobiner) |
| **SFTP** | Transfert de fichiers par SSH |
| **SHA256SUMS** | Fichier d'empreintes publié avec chaque release |
| **Spectateur** | Mode de partage en lecture seule |
| **tailnet** | Votre réseau privé Tailscale |
| **Tailscale Serve** | Publication d'un service en HTTPS sur le tailnet seulement |
| **Raccourci (Apple)** | Automatisation de l'application Raccourcis : sur iPhone, elle remplace le menu Partager de la PWA |
| **TOFU** | « Trust on first use » : la clé d'un hôte est mémorisée à la première connexion, un changement est signalé |
| **TOTP** | Code à usage unique de 6 chiffres renouvelé toutes les 30 s |
| **tmux** | Multiplexeur de terminal qui garde une session vivante malgré une coupure |
| **VAPID** | Identification du serveur pour les notifications push |
| **Version (de fichier)** | Copie chiffrée d'un fichier à un instant, conservée pour Rembobiner |
