# Installation sur Windows et macOS

## Windows 10 / 11 (sans droits administrateur)

Un script fait tout :

```powershell
git clone https://github.com/spp4tme/Corvus-.git C:\Corvus
cd C:\Corvus
powershell -ExecutionPolicy Bypass -File deploy\windows\install-windows.ps1
```

Il :

- vérifie Node.js 22.13+ (et l'installe avec `winget` s'il manque) ;
- installe les dépendances ;
- crée une **tâche planifiée « Corvus »** : démarrage à l'ouverture de session, fenêtre masquée, redémarrage automatique, journal
  dans `data\corvus.log` ;
- démarre Corvus et affiche le token.

Options :

| Option | Effet |
|---|---|
| `-Port 7681` | Autre port d'écoute |
| `-NoAutostart` | Pas de tâche planifiée |
| `-Uninstall` | Retire la tâche et arrête Corvus ; le dossier `data\` est conservé |

Sans script : `npm ci` puis `npm start`, ou
`powershell -ExecutionPolicy Bypass -File deploy\windows\start-corvus.ps1`.

> Le script Windows n'a pas encore été éprouvé sur une vraie machine : voir [Limites connues](Limites-connues).

## macOS

Installez Node.js 22.13+ (`brew install node`), puis :

```bash
npm ci && npm start
```

Pour un démarrage automatique, créez un agent `launchd` (`~/Library/LaunchAgents/corvus.plist`) qui lance
`node /chemin/vers/corvus/server/index.js` avec `RunAtLoad` et `KeepAlive`.

## PC Linux

Utilisez le [script Linux](Installation-Linux), ou `npm ci && npm start` pour un essai sans service.

## Ensuite

Exposez Corvus sur le tailnet : [Tailscale et PWA](Tailscale-et-PWA).

> Rappel : **PC éteint ou en veille = Corvus inaccessible** depuis le téléphone. Voir [Où l'héberger](Choisir-ou-heberger).
