# Invertir

Reproducir un video al revés, sonido incluido.

**Categoría** : Transformación · **Identificador** : `reverseVideo`

## Dónde usarlo

- **[Página del módulo](https://pixlub.com/es/module/reverseVideo)** : Suelte sus archivos, ajuste y descargue: el módulo por sí solo, sin nada más.
- **[Editor de video](https://pixlub.com/es/video/editor)** : Añádalo como efecto en un clip del montaje.

## Entradas

Los archivos que acepta la página del módulo: suéltelos en la zona de importación o haga clic en ella para buscarlos. Un archivo de otro formato se descarta, con un mensaje que recuerda los formatos permitidos.

| Entrada | Formatos aceptados | Archivos |
| --- | --- | --- |
| **Video** (obligatoria)<br />Video reproducido al revés. | `MP4`, `WebM`, `MOV`, `MKV` | Un archivo |

## Presentación en video

[![Reproducción al revés y luego una sola parte invertida.](../../../../assets/modules/reverseVideo/demo.en.webp)](../../../../assets/modules/reverseVideo/demo.en.mp4)

▶ [Ver el video](../../../../assets/modules/reverseVideo/demo.en.mp4) : Reproducción al revés y luego una sola parte invertida.

1. `0:00` Import a video
2. `0:03` Play backwards
3. `0:10` Reverse only one part
4. `0:19` Export the result

## Uso

1. **Importar**

   Suelte un video: la línea de tiempo ya sigue el orden de la salida, con el final del video a la izquierda.

2. **Conservar una parte**

   Tire de los tiradores de la línea de tiempo, o escriba el inicio y el fin en segundos.

## Ajustes

| Ajuste | Efecto |
| --- | --- |
| **Inicio / Fin** | Parte invertida, en segundos del video original (0 como fin = hasta el final). |
| **Conservar el sonido** | Marcado: el sonido también se invierte. Desmarcado: el video sale sin sonido. |

## Consejos

- La vista previa se reproduce al revés sin sonido; la exportación lo conserva.
- Un video se decodifica hacia delante: la exportación lo lee por lotes de fotogramas, algo más despacio que un [Recorte](../trimVideo/README.md).

## Exportación

El resultado se exporta desde la página del módulo o desde el editor de video, en MP4, WebM u otro contenedor de video, sin salir de su navegador.

- **[El editor de video](../../../../01-app/es/03-video/01-video-editor.md)** : Editar, ajustar los efectos y exportar un video.
