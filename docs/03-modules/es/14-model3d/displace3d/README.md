# Desplazamiento 3D

Esculpe un objeto 3D del grafo con una imagen: cada punto de la malla sale o entra según la claridad de la textura en ese lugar. Una textura animada hace moverse el relieve.

**Categoría** : 3D · **Identificador** : `displace3d`

## Dónde usarlo

- **[Grafo de imagen](https://pixlub.com/es/image/graph)** : Conéctelo a otros módulos para componer un efecto más complejo.

## Entradas

Los archivos que acepta la página del módulo: suéltelos en la zona de importación o haga clic en ella para buscarlos. Un archivo de otro formato se descarta, con un mensaje que recuerda los formatos permitidos.

| Entrada | Formatos aceptados | Archivos |
| --- | --- | --- |
| **Textura de desplazamiento** (obligatoria)<br />Imagen leída en escala de grises sobre los UV del objeto: claro = el punto sale, oscuro = se queda (o entra, según el nivel neutro). | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | Un archivo |

> [!NOTE]
> **Guía en preparación**
>
> Este módulo todavía no tiene una guía detallada. Sus ajustes muestran su descripción en la aplicación; la vista API enumera cada uno de ellos con sus límites.
