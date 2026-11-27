# Comparer une configuration entre hôtes

*Nouveau en 1.1.* Choisissez un fichier (par exemple `/etc/ssh/sshd_config`) et **2 à 5 hôtes** : Corvus lit le fichier sur chacun
(par SFTP, sans shell) et affiche les différences **côte à côte**, en repliant les blocs identiques.

<p align="center"><img src="https://raw.githubusercontent.com/spp4tme/Corvus-/main/docs/img/comparer.png" alt="Comparer une configuration" width="680"></p>

## Utiliser

1. Ouvrez **Comparer** (menu *Plus* sur mobile).
2. Saisissez le chemin du fichier (le même sur tous les hôtes ; `~/…` vise le dossier personnel de chacun).
3. Cochez de 2 à 5 hôtes. Le **premier** sert de référence ; chaque autre hôte est comparé à lui.
4. **Comparer**. Les lignes différentes sont colorées (modifiée, absente à droite, absente à gauche) ; les blocs identiques sont repliés.

## Valeurs sensibles

Par défaut, **la valeur des lignes sensibles est masquée côté serveur** : elle ne quitte pas Corvus. Sont masquées :

- les lignes dont la clé contient `password`, `passwd`, `passphrase`, `secret`, `token`, `api_key`, `private_key`, `key`, `credential`… ;
- les blocs `-----BEGIN … PRIVATE KEY-----` entiers.

Les réglages de type interrupteur restent visibles (`PasswordAuthentication no`, `PermitRootLogin prohibit-password`…) : ce ne sont
pas des secrets et c'est justement ce qu'on veut comparer. La comparaison se fait sur le **vrai** texte : deux mots de passe
différents apparaissent comme une ligne modifiée, sans qu'on voie leur valeur.

**Révéler les valeurs masquées** demande une confirmation et est **écrit dans le journal** (événement `compare-reveal`).

## Limites et sécurité

| Règle | Valeur |
|---|---|
| Droits | **lecteur** sur **chaque** hôte lu ; un hôte non accordé répond 404 avant toute lecture |
| Taille | 512 Ko par fichier |
| Fichier binaire ou non UTF-8 | refusé (erreur par hôte, les autres sont comparés) |
| Lignes | 20 000 au plus ; fichiers « trop différents » refusés ; 4 000 lignes de résultat |
| Fins de ligne | `\n` et `\r\n` sont équivalents (information « CRLF » affichée) |
| Journal | qui a comparé quel fichier sur quels hôtes — **jamais le contenu** |

API : [`POST /api/compare`](API#comparer).
