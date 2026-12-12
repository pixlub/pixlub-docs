# Inverser

Lire une vidéo à l'envers, son compris.

**Catégorie** : Transformation · **Identifiant** : `reverseVideo`

## Où l'utiliser

- **[Page du module](https://pixlub.com/fr/module/reverseVideo)** : Déposez vos fichiers, réglez, téléchargez : le module seul, sans rien d'autre.
- **[Éditeur vidéo](https://pixlub.com/fr/video/editor)** : Posez-le en effet sur un plan du montage.

## Entrées

Les fichiers que la page du module accepte : déposez-les sur la zone d’import, ou cliquez dessus pour parcourir. Un fichier d’un autre format est écarté, avec un message qui rappelle les formats permis.

| Entrée | Formats acceptés | Fichiers |
| --- | --- | --- |
| **Vidéo** (obligatoire)<br />Vidéo lue à l'envers. | `MP4`, `WebM`, `MOV`, `MKV` | Un fichier |

## Présentation vidéo

[![Lecture à l'envers, puis un seul passage inversé.](../../../../assets/modules/reverseVideo/demo.fr.webp)](../../../../assets/modules/reverseVideo/demo.fr.mp4)

▶ [Voir la vidéo](../../../../assets/modules/reverseVideo/demo.fr.mp4) : Lecture à l'envers, puis un seul passage inversé.

1. `0:00` Importer une vidéo
2. `0:03` Lire à l'envers
3. `0:10` N'inverser qu'un passage
4. `0:20` Exporter le résultat

## Utilisation

1. **Importer**

   Déposez une vidéo : la timeline suit déjà l'ordre de la sortie, la fin de la vidéo à gauche.

2. **Garder un passage**

   Tirez les poignées de la timeline, ou tapez le début et la fin en secondes.

## Réglages

| Réglage | Effet |
| --- | --- |
| **Début / Fin** | Passage inversé, en secondes de la vidéo d'origine (0 en fin = jusqu'au bout). |
| **Garder le son** | Coché : le son est inversé lui aussi. Décoché : la vidéo sort muette. |

## Astuces

- L'aperçu se lit à l'envers sans le son ; l'export, lui, le garde.
- Une vidéo se décode vers l'avant : l'export la lit par paquets d'images, un peu plus lentement qu'une [Découpe](../trimVideo/README.md).

## Exportation

Le résultat s’exporte depuis la page du module ou l’éditeur vidéo, en MP4, WebM ou un autre conteneur vidéo, sans quitter votre navigateur.

- **[L’éditeur vidéo](../../../../01-app/fr/03-video/01-video-editor.md)** : Monter, régler les effets et exporter une vidéo.
