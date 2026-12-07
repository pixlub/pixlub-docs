# 3D

| Módulo | Descripción | API |
| --- | --- | --- |
| [Modelo 3D](./model3d/README.md) | Importa un modelo 3D (GLB, GLTF, OBJ, FBX, STL): materiales y animación. Su vista se elige con una «Cámara 3D»; se fusiona sobre una imagen con «Fusión de modelo 3D». | — |
| [Fusión de modelo 3D](./model3dMerge/README.md) | Renderiza un modelo 3D y lo superpone sobre una imagen: posición, rotación, escala. | — |
| [Forma 3D](./shape3d/README.md) | Crea un objeto 3D básico (cubo, plano, esfera, cilindro, cono, anillo): malla, transformación y un material por cara, ajustado en el sitio o conectado desde un nodo Material. | — |
| [Deformación 3D](./deform3d/README.md) | Deforma un objeto 3D del grafo: viento de bandera, pliegue, torsión, onda, ruido o afilado. El viento, la onda, el ruido y la torsión se mueven solos en el tiempo, en un bucle sin costura. | — |
| [Escena 3D](./scene3d/README.md) | La Fusión del 3D: reúne varios objetos 3D del grafo en uno solo. Cada objeto conserva sus materiales y su animación, y recibe en la lista su posición, rotación y escala. | — |
| [Subdivisión 3D](./subdivide3d/README.md) | Corta las facetas de un objeto 3D del grafo y lo redondea si se sube el suavizado: más detalle para una deformación o un desplazamiento, aristas suavizadas. | — |
| [Desplazamiento 3D](./displace3d/README.md) | Esculpe un objeto 3D del grafo con una imagen: cada punto de la malla sale o entra según la claridad de la textura en ese lugar. Una textura animada hace moverse el relieve. | — |
| [Repetición 3D](./repeat3d/README.md) | Copia un objeto 3D del grafo en línea, en círculo o en cuadrícula: una escalera, una corona, un muro de cubos, sin recalcular la malla de cada copia. | — |
| [Partículas 3D](./particles3d/README.md) | Siembra un objeto 3D del grafo en partículas: forma de emisión (punto, cuadrado, círculo, cubo, esfera o Camino 3D), impulso, gravedad, suelo, rotación, tamaño y color a lo largo de la vida. La animación se repite sin costura. | — |
| [Camino 3D](./path3d/README.md) | Traza un camino en el espacio: puntos unidos en curva, abiertos o en bucle, o un camino predefinido (círculo, espiral, onda, nudo). Para conectar a las Partículas 3D y que lo sigan. | — |
| [Cámara 3D](./camera3d/README.md) | Da su vista a un modelo 3D: colocación de la cámara (órbita, vista fija o libre), distancia, focal e iluminación. El modelo sale con esta vista, listo para fusionarse sobre una imagen. | — |
