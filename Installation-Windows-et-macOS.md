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

> **Port 7680** : sur Windows 10/11 il est souvent déjà pris par Windows lui-même (optimisation de distribution de Windows Update, `svchost`). Le script le détecte, le dit et prend le
> port suivant libre (ex. 7681) ; avec `-Port N` explicite et occupé, il refuse au lieu de changer de port. L'adresse affichée à la fin est la bonne.
>
> Le script a été essayé pour de vrai sur un Windows 11 le 2026-11-28 (installation, tâche planifiée, désinstallation) ; pas encore après un redémarrage de Windows : voir [Limites connues](Limites-connues).

> **Vous avez déjà Corvus sur un Raspberry Pi ou un serveur ?** Inutile d'installer un second Corvus sur le PC : installez-y seulement l'**agent** (voir plus bas) et ajoutez le PC comme hôte **« agent seul »** (méthode d'authentification « Aucune » : ni utilisateur, ni mot de passe, voir [Agent : installation](Agent-installation#hôte-agent-seul-sans-ssh)).

## macOS

Installez Node.js 22.13+ (`brew install node`), puis :

```bash
npm ci && npm start
```

Pour un démarrage automatique, créez un agent `launchd` (`~/Library/LaunchAgents/corvus.plist`) qui lance
`node /chemin/vers/corvus/server/index.js` avec `RunAtLoad` et `KeepAlive`.

## L'agent sur Windows et macOS (facultatif, lecture seule)

Corvus peut superviser un hôte Windows ou macOS **par SSH seulement** (rien à installer), ou avec l'**agent** Rust, qui s'y connecte *vers* Corvus (aucun port ouvert). Hors Linux, l'agent **ne fait que lire** : métriques (`cpu`, `mem`, `swap`, `df:<disque>`, `uptime`, `net:rx`/`net:tx`), liste des processus ([Radiographie](Radiographie-et-empreinte)) et évènements de fichiers. Il n'y a ni restauration, ni gel de processus, ni isolement réseau, ni prévisualisation, ni anti-ransomware, ni écrivain exact (fanotify) : l'interface **grise ces fonctions en expliquant pourquoi**, et le serveur répond `409` au lieu d'envoyer l'action.

> **Ce qui a été observé, et ce qui ne l'a pas été.** La CI GitHub compile l'agent et exécute ses tests sur Windows et sur deux macOS (Apple Silicon et Intel). Le **vrai binaire Windows** a été essayé contre un vrai serveur Corvus sur un Windows 11 : enrôlement, connexion authentifiée, métriques, liste des processus, évènement de fichier, ACL réelle de l'identité. Puis **`install.ps1` et le service Windows de bout en bout** (service sous `NT SERVICE\CorvusAgent`, redémarrage après un crash, désinstallation propre ; essai du 2026-11-28 contre un serveur local en HTTP). **Pas observé** : **tout** sur un Mac réel.

### Windows (x64)

Écran **Agents → Installer un agent → Windows** : Corvus affiche une commande à coller dans PowerShell **ouvert en administrateur** (le script est téléchargé puis exécuté, jamais passé à `Invoke-Expression`) :

```powershell
Invoke-WebRequest https://<corvus>/api/agent/install.ps1 -OutFile install.ps1; .\install.ps1 -Server https://<corvus> -Token <jeton>
```

Lisez le script avant (`install.ps1`), ou essayez `-DryRun`. Il vérifie le SHA-256 du binaire **avant** de l'exécuter, l'installe dans `C:\Program Files\Corvus Agent` (refusé si un non-administrateur peut y écrire), crée l'identité dans `C:\ProgramData\CorvusAgent` avec une ACL **sans héritage** (SYSTEM, Administrateurs et le compte du service), puis crée le service **CorvusAgent** (compte virtuel `NT SERVICE\CorvusAgent`, redémarrage automatique). `-Uninstall` retire le service ; `-RemoveData` efface aussi l'identité (révoquez ensuite l'agent dans Corvus).

### macOS (Apple Silicon et Intel) — expérimental

Même écran, choix **macOS** : `curl -fsSL https://<corvus>/api/agent/install.sh | sudo sh -s -- --server … --token …`. Le script installe le binaire et l'identité dans `/Library/Application Support/CorvusAgent` (propriété de root : **jamais `/usr/local/bin`**, que l'utilisateur possède souvent avec Homebrew), puis un LaunchDaemon `com.corvus.agent`. Journal : `/var/log/corvus-agent.log`. Retrait : `sudo launchctl bootout system/com.corvus.agent`, puis supprimer le plist et le dossier.
Le binaire n'est **pas signé** (le script retire l'attribut de quarantaine). **Expérimental** : jamais essayé sur un Mac réel.

## Ajouter le terminal et les fichiers à un PC Windows (OpenSSH)

L'agent donne les métriques et les processus. Pour **ouvrir un terminal** et **parcourir les fichiers** du PC, il faut un serveur SSH. Si « Fonctionnalités facultatives → OpenSSH Server » n'est pas proposé (ou échoue), installez la
version de Microsoft par `winget` :

```powershell
winget install --id Microsoft.OpenSSH.Preview -e
```

L'installateur **demande lui-même l'élévation** (fenêtre UAC) et **configure le service `sshd`** : démarrage automatique, déjà démarré. Rien d'autre n'est nécessaire (n'exécutez **pas** `Set-Service` / `Start-Service` : ils échouent
sans droits d'administrateur et ne servent à rien). Vérifiez :

```powershell
Get-Service sshd                                   # Running / Automatic
Test-NetConnection 100.x.y.z -Port 22              # votre adresse Tailscale : TcpTestSucceeded = True
```

**Pare-feu.** L'installateur crée la règle entrante « OpenSSH SSH Server Preview (sshd) » pour le profil réseau **Privé** seulement, avec « adresses distantes : n'importe laquelle ». Tailscale est en profil Privé, le Wi-Fi domestique
est généralement **Public** : le port 22 n'est alors joignable que depuis le tailnet. Par prudence (si un réseau passait un jour en Privé), restreignez la règle à Tailscale, dans un PowerShell **ouvert en administrateur**
(clic droit sur PowerShell → *Exécuter en tant qu'administrateur*) :

```powershell
Set-NetFirewallRule -DisplayName 'OpenSSH SSH Server Preview (sshd)' -RemoteAddress 100.64.0.0/10
```

Dans Corvus, modifiez l'hôte : adresse Tailscale du PC, port 22, méthode **Mot de passe** (ou clé), **utilisateur = votre compte Windows** et le mot de passe de ce compte (avec un compte Microsoft, c'est le mot de passe du compte,
**pas** le code PIN). Le terminal ouvre `cmd.exe` ; les fonctions qui supposent un shell POSIX (supervision par SSH, Docker, playbooks) sont désactivées, et le SFTP utilise des chemins `/C:/Users/…`.
*Validé : Win32-OpenSSH 10.4 sur un Windows 11 (installation par `winget`, service démarré, port 22 joignable par l'adresse Tailscale, bannière SSH ; terminal et SFTP essayés avec la version portable et une clé). Pas essayé
avec l'authentification par mot de passe d'un compte Microsoft.*

## PC Linux

Utilisez le [script Linux](Installation-Linux), ou `npm ci && npm start` pour un essai sans service.

## Ensuite

Exposez Corvus sur le tailnet : [Tailscale et PWA](Tailscale-et-PWA).

> Rappel : **PC éteint ou en veille = Corvus inaccessible** depuis le téléphone. Voir [Où l'héberger](Choisir-ou-heberger).
