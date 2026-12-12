# Reencuadrar

Conservar una zona de un video, en formato libre o fijo (9:16, 1:1, 16:9…).

**Categoría** : Transformación · **Identificador** : `cropVideo`

## Dónde usarlo

- **[Página del módulo](https://pixlub.com/es/module/cropVideo)** : Suelte sus archivos, ajuste y descargue: el módulo por sí solo, sin nada más.
- **[Editor de video](https://pixlub.com/es/video/editor)** : Añádalo como efecto en un clip del montaje.

## Entradas

Los archivos que acepta la página del módulo: suéltelos en la zona de importación o haga clic en ella para buscarlos. Un archivo de otro formato se descarta, con un mensaje que recuerda los formatos permitidos.

| Entrada | Formatos aceptados | Archivos |
| --- | --- | --- |
| **Video** (obligatoria)<br />Video del que se conserva una zona. | `MP4`, `WebM`, `MOV`, `MKV` | Un archivo |

## Presentación en video

[![Formato 9:16, zona colocada en la vista previa y exportación.](../../../../assets/modules/cropVideo/demo.en.webp)](../../../../assets/modules/cropVideo/demo.en.mp4)

▶ [Ver el video](../../../../assets/modules/cropVideo/demo.en.mp4) : Formato 9:16, zona colocada en la vista previa y exportación.

1. `0:00` Import a video
2. `0:03` Story format: 9:16
3. `0:07` Place the area on the preview
4. `0:15` Export the result

## Uso

1. **Importar**

   Suelte un video.

2. **Elegir el formato**

   **9:16** para una historia, **1:1** para un cuadrado, **Libre** para ajustar ancho y alto por separado.

3. **Colocar la zona**

   Arrástrela en la vista previa y tire de sus tiradores; **Alt** amplía desde el centro.

## Ajustes

| Ajuste | Efecto |
| --- | --- |
| **Formato** | Proporciones de la zona: libre, luego 9:16, 4:5, 1:1, 16:9 y 3:4, 4:3, 3:2, 21:9. |
| **Tamaño** | Con un formato: parte del mayor encuadre que cabe en el video. Libre: ancho y alto, en %. |
| **Centro** | Posición de la zona, en %; nunca sale de la imagen. |

El tamaño de salida aparece en la vista previa («Salida …»): es el de la zona, sin ampliar.

## Consejos

- Para pasar un video horizontal a historia, elija **9:16** y siga al sujeto moviendo la zona.
- El sonido se copia tal cual, sin recodificar.

## Exportación

El resultado se exporta desde la página del módulo o desde el editor de video, en MP4, WebM u otro contenedor de video, sin salir de su navegador.

- **[El editor de video](../../../../01-app/es/03-video/01-video-editor.md)** : Editar, ajustar los efectos y exportar un video.
