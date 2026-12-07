# 3D

| Module | Description | API |
| --- | --- | --- |
| [Modèle 3D](./model3d/README.md) | Importe un modèle 3D (GLB, GLTF, OBJ, FBX, STL) : matériaux et animation. Sa vue se choisit par une « Caméra 3D » ; il se fusionne sur une image via « Fusion Modèle 3D ». | — |
| [Fusion Modèle 3D](./model3dMerge/README.md) | Rend un modèle 3D et le superpose sur une image : position, rotation, échelle. | — |
| [Forme 3D](./shape3d/README.md) | Crée un objet 3D de base (cube, plan, sphère, cylindre, cône, anneau) : maillage, transformation, et un matériau par face, réglé sur place ou relié depuis un nœud Matériau. | — |
| [Déformation 3D](./deform3d/README.md) | Déforme un objet 3D du graphe : vent d'un drapeau, pli, torsion, vague, bruit ou effilage. Le vent, la vague, le bruit et la torsion bougent seuls dans le temps, en boucle sans raccord. | — |
| [Scène 3D](./scene3d/README.md) | La Fusion de la 3D : réunit plusieurs objets 3D du graphe en un seul. Chaque objet garde ses matériaux et son animation, et reçoit dans la liste sa position, sa rotation et son échelle. | — |
| [Subdivision 3D](./subdivide3d/README.md) | Recoupe les facettes d'un objet 3D du graphe, et l'arrondit si le lissage est monté : plus de détail pour une déformation ou un déplacement, des arêtes adoucies. | — |
| [Déplacement 3D](./displace3d/README.md) | Sculpte un objet 3D du graphe par une image : chaque point du maillage sort ou rentre selon la clarté de la texture à cet endroit. Une texture animée fait bouger le relief. | — |
| [Répétition 3D](./repeat3d/README.md) | Copie un objet 3D du graphe en ligne, en cercle ou en grille : un escalier, une couronne, un mur de cubes, sans recalculer le maillage de chaque copie. | — |
| [Particules 3D](./particles3d/README.md) | Sème un objet 3D du graphe en particules : forme d'émission (point, carré, cercle, cube, sphère ou Chemin 3D), élan, gravité, sol, rotation, taille et couleur au fil de la vie. L'animation boucle sans raccord. | — |
| [Chemin 3D](./path3d/README.md) | Trace un chemin dans l'espace : des points reliés en courbe, ouverts ou en boucle, ou un chemin tout fait (cercle, spirale, vague, nœud). À relier aux Particules 3D pour qu'elles le suivent. | — |
| [Caméra 3D](./camera3d/README.md) | Donne sa vue à un modèle 3D : placement de la caméra (orbite, vue fixe ou libre), distance, focale et éclairage. Le modèle sort avec cette vue, prêt à être fusionné sur une image. | — |
