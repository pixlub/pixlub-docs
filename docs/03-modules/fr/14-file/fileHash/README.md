# Empreinte de fichier

Calculer l'empreinte SHA-256, SHA-1, SHA-512, MD5, CRC32 ou BLAKE3 d'un fichier, et vérifier qu'il correspond à celle publiée.

**Catégorie** : Fichiers · **Identifiant** : `fileHash`

## Où l'utiliser

- **[Page du module](https://pixlub.com/fr/module/fileHash)** : Déposez vos fichiers, réglez, téléchargez : le module seul, sans rien d'autre.

## Utilisation

1. **Importer**

   Déposez un ou plusieurs fichiers, de toute taille : ils sont lus par morceaux, sans quitter votre appareil.

2. **Vérifier**

   Collez l'empreinte publiée, ou déposez la liste fournie avec le téléchargement (SHA256SUMS, .sha256, .md5) : chaque fichier est marqué conforme ou différent.

3. **Télécharger**

   Le rapport s'exporte au format des outils en ligne de commande (sha256sum, md5sum).

## Réglages

| Réglage | Effet |
| --- | --- |
| **Algorithmes** | Les empreintes calculées : SHA-256, SHA-1, SHA-512, MD5, CRC32, BLAKE3. |
| **Empreinte attendue** | Son algorithme se déduit de sa longueur ; il est calculé même s'il n'est pas coché. |

## Astuces

- Un clic sur une empreinte la sélectionne en entier, prête à copier.
- Préférez SHA-256 : MD5 et SHA-1 ne protègent plus d'une falsification volontaire.
