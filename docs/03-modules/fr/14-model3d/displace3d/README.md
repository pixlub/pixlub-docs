# Déplacement 3D

Sculpte un objet 3D du graphe par une image : chaque point du maillage sort ou rentre selon la clarté de la texture à cet endroit. Une texture animée fait bouger le relief.

**Catégorie** : 3D · **Identifiant** : `displace3d`

## Où l'utiliser

- **[Graphe d'image](https://pixlub.com/fr/image/graph)** : Reliez-le à d'autres modules pour composer un effet plus complexe.

## Entrées

Les fichiers que la page du module accepte : déposez-les sur la zone d’import, ou cliquez dessus pour parcourir. Un fichier d’un autre format est écarté, avec un message qui rappelle les formats permis.

| Entrée | Formats acceptés | Fichiers |
| --- | --- | --- |
| **Texture de déplacement** (obligatoire)<br />Image lue en niveaux de gris sur les UV de l'objet : clair = le point sort, sombre = il reste (ou rentre, selon le niveau neutre). | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | Un fichier |

> [!NOTE]
> **Guide en préparation**
>
> Ce module n'a pas encore de guide détaillé. Ses réglages s'affichent avec leur description dans l'application ; la vue API liste chacun d'eux avec ses limites.
