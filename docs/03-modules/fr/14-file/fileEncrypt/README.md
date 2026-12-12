# Chiffrer un fichier

Protéger n'importe quels fichiers par un mot de passe en AES-256 (ZIP, 7z, OpenPGP, PDF protégé ou fichier chiffré tel quel), ou les déchiffrer, dans le navigateur.

**Catégorie** : Fichiers · **Identifiant** : `fileEncrypt`

## Où l'utiliser

- **[Page du module](https://pixlub.com/fr/module/fileEncrypt)** : Déposez vos fichiers, réglez, téléchargez : le module seul, sans rien d'autre.

## Utilisation

1. **Importer**

   Déposez les fichiers à protéger. Un fichier protégé déposé seul (ZIP, 7z, .gpg ou PDF) passe en mode Déchiffrer.

2. **Choisir un mot de passe**

   Saisissez-le dans les réglages ; ni lui ni les fichiers ne quittent votre appareil.

3. **Télécharger**

   Le bouton ouvre la fenêtre d'export : choisissez le format, les fichiers sont chiffrés à ce moment-là.

## Formats

| Format | Résultat | S'ouvre avec |
| --- | --- | --- |
| **ZIP chiffré** | Une archive `.zip` en AES-256 | 7-Zip, WinRAR, The Unarchiver, Pixlub |
| **7z** | Une archive `.7z` en AES-256, noms des fichiers chiffrés | 7-Zip, WinRAR, Keka, Pixlub |
| **OpenPGP** | Un fichier `.gpg` par fichier, qui garde son nom | GnuPG, Kleopatra, GPG Suite, Pixlub |
| **PDF protégé** | Le PDF reste un PDF (seulement si tous les fichiers sont des PDF) | Tout lecteur de PDF |

## Réglages

| Réglage | Effet |
| --- | --- |
| **Action** | Chiffrer les fichiers ou déchiffrer le fichier déposé. |
| **Méthode** | Fichier protégé (formats ci-dessus) ou Manuel (octets chiffrés tels quels). |
| **Mot de passe** | Pour un ZIP : lettres sans accent, chiffres et signes courants. |
| **Nom de l’archive** | Nom du ZIP ou du 7z ; par défaut celui du premier fichier. |
| **Masquer les noms** | Dans la fenêtre d'export, pour un ZIP : range les fichiers dans un second ZIP chiffré. |

## Mode manuel

Le fichier lui-même est chiffré, sans archive autour : une image `.png` devient `image.png.enc` (ou garde son nom), et un fichier chiffré ailleurs se déchiffre avec les mêmes réglages.

| Réglage | Effet |
| --- | --- |
| **Algorithme** | AES-GCM (vérifie que rien n'a changé, recommandé), AES-CBC ou AES-CTR. |
| **Clé** | Mot de passe (dérivé par PBKDF2) ou clé hexadécimale de 32 ou 64 caractères. |
| **Taille de clé, itérations, hachage** | Réglages de PBKDF2 : 256 bits, 600 000 itérations et SHA-256 par défaut. |
| **Disposition** | En tête : sel puis IV avant les données. OpenSSL : compatible avec `openssl enc -pbkdf2` (CBC ou CTR). Brut : données seules, sel et IV notés dans un fichier texte à côté. |
| **Garder le nom du fichier** | Sans cette case, `.enc` s'ajoute au nom ; il est retiré au déchiffrement. |

Un fichier produit par `openssl enc` est reconnu à l'import et passe seul en mode manuel, disposition OpenSSL. Pour le relire en ligne de commande : `openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 -in image.png.enc -out image.png`.

## Astuces

- Le ZIP intégré de Windows (l'Explorateur) ne sait pas ouvrir l'AES-256 : utilisez 7-Zip ou WinRAR.
- Sans le mot de passe, les fichiers ne peuvent plus être ouverts : notez-le en lieu sûr.
