# Forme

Dessiner une forme vectorielle : coins réglés un par un, pièces réunies ou creusées, couleur, dégradé ou média à l'intérieur.

**Catégorie** : Génération · **Identifiant** : `shape`

## Où l'utiliser

- **[Page du module](https://pixlub.com/fr/module/shape)** : Déposez vos fichiers, réglez, téléchargez : le module seul, sans rien d'autre.
- **[Graphe d'image](https://pixlub.com/fr/image/graph)** : Reliez-le à d'autres modules pour composer un effet plus complexe.

## Entrées

Les fichiers que la page du module accepte : déposez-les sur la zone d’import, ou cliquez dessus pour parcourir. Un fichier d’un autre format est écarté, avec un message qui rappelle les formats permis.

| Entrée | Formats acceptés | Fichiers |
| --- | --- | --- |
| **Média** (facultative)<br />Image facultative vue à travers la forme, à la place de sa couleur ; le contour reste par-dessus. | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | Un fichier |
| **Arrière-plan** (facultative)<br />Image facultative posée sous la forme ; reliée, elle donne sa taille au résultat et la forme s'y place. | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | Un fichier |

## Présentation vidéo

[![Arrondir un coin, ajouter une pièce, les réunir, colorer, puis une image dans la forme.](../../../../assets/modules/shape/demo.fr.webp)](../../../../assets/modules/shape/demo.fr.mp4)

▶ [Voir la vidéo](../../../../assets/modules/shape/demo.fr.mp4) : Arrondir un coin, ajouter une pièce, les réunir, colorer, puis une image dans la forme.

1. `0:00` Le rendu s’affiche d’emblée
2. `0:01` Arrondir un coin à sa pastille
3. `0:04` Ajouter une pièce
4. `0:07` Réunir au concepteur de forme
5. `0:09` Couleur
6. `0:15` Une image dans la forme
7. `0:18` Exporter le résultat

## Utilisation

1. **Retoucher la forme**

   L'aperçu ouvre l'éditeur de forme : la flèche blanche (**D**) déplace les points, les pastilles rondes arrondissent les coins.

2. **Ajouter des pièces**

   Rectangle (**M**), ellipse (**E**), polygone, étoile ou plume (**P**) tracent une pièce de plus. Le concepteur de forme (**B**) réunit les zones glissées, Alt + clic les retire.

3. **Remplir**

   Couleur, dégradé ou image branchée sur l'entrée **Média**. Un double-clic dans la forme cadre le média : glisser le déplace, ses coins l'agrandissent ; Échap ou un nouveau double-clic termine.

4. **Placer sur un fond**

   Une image branchée sur l'entrée **Arrière-plan** passe sous la forme et donne sa taille au résultat. La flèche noire (**V**) glisse la forme où l'on veut dessus.

5. **Tourner**

   Le point au-dessus de la forme la fait pivoter : Maj par crans de 15°, Ctrl coupe l'aimant des quarts de tour.

## Réglages

| Réglage | Effet |
| --- | --- |
| **Forme** | Forme du catalogue, ou forme libre une fois retouchée. |
| **Couleur** / **Remplissage intérieur** | Couleur ou dégradé ; fondu depuis le centre. |
| **Contour** | Épaisseur, couleur et style (plein, tirets, points). |
| **Coins** | Arrondi commun ou coin par coin, et style : rond, rond inversé ou droit. |
| **Média** | Image vue à travers la forme : remplir ou entière, échelle, décalage. |
| **Dimensions** | Taille de la forme, en pixels, ou **Relative** : en % de l'arrière-plan, sinon de la taille du rendu ; la forme suit alors leur taille, un cercle reste rond. |
| **Taille du rendu** | **Forme** : l'image suit la forme et son contour. **Libre** : l'image prend la taille donnée, la forme s'y place, transparente autour. Un arrière-plan branché donne toujours sa taille. |
| **Position** | Décalage de la forme depuis le centre de l'arrière-plan ou du rendu libre, en %, et rotation autour de son centre. |
| **Arrière-plan** | Opacité de l'image branchée sous la forme. |

## Astuces

- Une photo dans un cercle donne un avatar en un geste.
- Rendu **Libre** en 1920 × 1080 et rectangle à 100 % en taille **Relative** : un fond uni ou en dégradé pour tout le graphe.
- Un double-clic sur la pastille d'un coin change son style, pour ce coin seul. Sur une image ou une vidéo, il change celui de ses quatre coins.
- Les mêmes coins (arrondi et style) se règlent sur une image ou une vidéo dans l'éditeur d'image, la présentation et le montage.

## Exportation

Le bouton **Télécharger** enregistre le résultat dans le format du fichier importé : une photo JPEG ressort en JPEG. Le menu à sa droite ouvre les **Paramètres d’export** pour choisir un autre format, régler la qualité, la taille ou le fond, et propose **Copier l’image**.

- **[La modale d’exportation](../../../../01-app/fr/02-image/04-exportation.md)** : Tous les formats, leurs réglages, le traitement local ou serveur, les lots et le dossier local.
