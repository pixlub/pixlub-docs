# Forma

Dibujar una forma vectorial: esquinas ajustadas una a una, piezas unidas o vaciadas, color, degradado o medio dentro.

**Categoría** : Generación · **Identificador** : `shape`

## Dónde usarlo

- **[Página del módulo](https://pixlub.com/es/module/shape)** : Suelte sus archivos, ajuste y descargue: el módulo por sí solo, sin nada más.
- **[Grafo de imagen](https://pixlub.com/es/image/graph)** : Conéctelo a otros módulos para componer un efecto más complejo.

## Entradas

Los archivos que acepta la página del módulo: suéltelos en la zona de importación o haga clic en ella para buscarlos. Un archivo de otro formato se descarta, con un mensaje que recuerda los formatos permitidos.

| Entrada | Formatos aceptados | Archivos |
| --- | --- | --- |
| **Medio** (opcional)<br />Imagen opcional vista a través de la forma, en lugar de su color; el contorno queda por encima. | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | Un archivo |
| **Fondo** (opcional)<br />Imagen opcional colocada bajo la forma; si está conectada, define el tamaño del resultado y la forma se coloca sobre ella. | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | Un archivo |

## Presentación en video

[![Redondear una esquina, añadir una pieza, unirlas, colorear y luego una imagen dentro de la forma.](../../../../assets/modules/shape/demo.en.webp)](../../../../assets/modules/shape/demo.en.mp4)

▶ [Ver el video](../../../../assets/modules/shape/demo.en.mp4) : Redondear una esquina, añadir una pieza, unirlas, colorear y luego una imagen dentro de la forma.

1. `0:00` The render shows right away
2. `0:01` Round a corner by its dot
3. `0:04` Add a piece
4. `0:07` Unite with the shape builder
5. `0:09` Colour
6. `0:15` An image inside the shape
7. `0:18` Export the result

## Uso

1. **Retocar la forma**

   La vista previa abre el editor de forma: la flecha blanca (**D**) mueve los puntos, los puntos redondos redondean las esquinas.

2. **Añadir piezas**

   Rectángulo (**M**), elipse (**E**), polígono, estrella o pluma (**P**) trazan una pieza más. El generador de formas (**B**) une las zonas arrastradas, Alt + clic las quita.

3. **Rellenar**

   Color, degradado o una imagen conectada a la entrada **Medio**. Un doble clic dentro de la forma encuadra el medio: arrastrar lo mueve, sus esquinas lo amplían; Esc u otro doble clic termina.

4. **Colocar sobre un fondo**

   Una imagen conectada a la entrada **Fondo** pasa bajo la forma y define el tamaño del resultado. La flecha negra (**V**) arrastra la forma donde se quiera.

5. **Girar**

   El punto sobre la forma la hace girar: Mayús en pasos de 15°, Ctrl quita el imán de los cuartos de vuelta.

## Ajustes

| Ajuste | Efecto |
| --- | --- |
| **Forma** | Forma del catálogo, o forma libre una vez retocada. |
| **Color** / **Relleno interior** | Color o degradado; fundido desde el centro. |
| **Contorno** | Grosor, color y estilo (continuo, guiones, puntos). |
| **Esquinas** | Redondeo común o esquina por esquina, y estilo: redondo, redondo invertido o recto. |
| **Medio** | Imagen vista a través de la forma: rellenar o entera, escala, desplazamiento. |
| **Dimensiones** | Tamaño de la forma, en píxeles, o **Relativa**: en % del fondo, si no del tamaño del resultado; la forma sigue entonces su tamaño, un círculo sigue redondo. |
| **Tamaño del resultado** | **Forma**: la imagen sigue la forma y su contorno. **Libre**: la imagen toma el tamaño indicado, la forma se coloca en ella, transparente alrededor. Un fondo conectado siempre define el tamaño. |
| **Posición** | Desplazamiento de la forma desde el centro del fondo o del resultado libre, en %, y rotación alrededor de su centro. |
| **Fondo** | Opacidad de la imagen conectada bajo la forma. |

## Consejos

- Una foto en un círculo da un avatar en un gesto.
- Resultado **Libre** en 1920 × 1080 y un rectángulo al 100 % en tamaño **Relativa**: un fondo liso o degradado para todo el grafo.
- Un doble clic en el punto de una esquina cambia su estilo, solo para esa esquina. En una imagen o un video, cambia el de sus cuatro esquinas.
- Las mismas esquinas (redondeo y estilo) se ajustan en una imagen o un video en el editor de imagen, la presentación y el montaje.

## Exportación

El botón **Descargar** guarda el resultado en el formato del archivo importado: una foto JPEG sale en JPEG. El menú a su derecha abre los **Ajustes de exportación** para elegir otro formato y ajustar la calidad, el tamaño o el fondo, y ofrece **Copiar la imagen**.

- **[La ventana de exportación](../../../../01-app/es/02-image/04-exportation.md)** : Todos los formatos, sus ajustes, el procesamiento local o en el servidor, los lotes y la carpeta local.
