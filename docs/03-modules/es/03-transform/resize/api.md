# Redimensionar: referencia de la API

Modifica las dimensiones de la imagen

[Ver cómo usarlo en el sitio](./README.md)

| Endpoint | Costo |
| --- | --- |
| `POST /v1/modules/resize` | 1 crédito por archivo |

## Archivos

| Campo | Obligatorio | Formatos | Descripción |
| --- | --- | --- | --- |
| `in` (Una imagen o varias) | sí | `PNG`, `JPEG`, `WebP`, `GIF`, `AVIF`, `BMP` | **Imagen(es)**<br />Imagen que se va a redimensionar. |

## Ajustes

### Dimensiones

| Ajuste | Tipo | Por defecto | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- |
| `size` | [`Size`](#type-size)<br />*Tamaño* | `{"width":0,"height":0,"unit":"px"}` | `px` Pixels : De 0 px a 8000 px.<br />`%` Porcentaje : De 0 % a 800 %. En porcentaje del ancho y del alto de la imagen.<br />`centimeters` Centímetros : De 0 cm a 500 cm. Convertido a píxeles mediante `dpi`.<br />`inches` Pulgadas : De 0 in a 200 in. Convertido a píxeles mediante `dpi`. | **Tamaño**<br />Ancho y alto deseados, en una misma unidad. Un lado a 0 («Auto») conserva el de la imagen o sigue las proporciones cuando están bloqueadas.<br />*Tamaño* : Objeto `Size`: `{ "width": 1280, "height": 720, "unit": "px" }`. Los límites de `width` y `height` dependen de `unit`: consulte los valores permitidos. Sin `unit`, `px`.<br />Estructura de Size y ejemplo : [`Size`](#type-size) |
| `lockAspect` | `boolean`<br />*Proporciones* | `true` |  | **Conservar las proporciones**<br />*Proporciones* : Cuando solo se indica una de las dimensiones `size.width`, `size.height`, la otra sigue las proporciones de la imagen; sin bloqueo, conserva la de la imagen. |
| `dpi` | `number`<br />*Resolución* | `300` | mín. 1 dpi · máx. 2400 dpi | **Resolución**<br />*Resolución* : Puntos por pulgada que convierten los `centimeters` e `inches` de `size` en píxeles; sin efecto en `px` ni en `%`. |

### Algoritmo

| Ajuste | Tipo | Por defecto | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- |
| `algorithm` | `string` | `"bilinear"` | `bilinear` Bilineal<br />`nearest` Vecino más próximo<br />`bicubic` Bicúbico | **Algoritmo**<br />Cómo se recalculan los píxeles. |

### Tamaño

| Ajuste | Tipo | Por defecto | Valores permitidos | Descripción |
| --- | --- | --- | --- | --- |
| `frameMethod` | `string` | `"module"` | `module` Módulo : El módulo amplía o reduce la imagen según lo que genera.<br />`source` Origen : El resultado conserva el tamaño de la imagen recibida.<br />`custom` Libre : El resultado toma el ancho y el alto elegidos. | **Método**<br />De dónde procede el tamaño del resultado. |
| `frameWidth` | `number` |  | mín. 1 px · máx. 16384 px | **Ancho**<br />Ancho del resultado, en píxeles.<br />*Se aplica cuando `frameMethod` = `custom` (Libre).* |
| `frameHeight` | `number` |  | mín. 1 px · máx. 16384 px | **Alto**<br />Alto del resultado, en píxeles.<br />*Se aplica cuando `frameMethod` = `custom` (Libre).* |
| `frameFit` | `string` | `"none"` | `none` Ninguno (recorta) : El resultado conserva su escala y se recorta.<br />`contain` Contener : Todo el resultado cabe en el tamaño.<br />`cover` Cubrir : El resultado llena el tamaño, aunque sobresalga.<br />`stretch` Estirar : El resultado se estira hasta el tamaño, sin conservar sus proporciones. | **Ajuste**<br />Cómo se coloca el resultado en el tamaño impuesto.<br />*Se aplica cuando `frameMethod` = `source` (Origen) o `custom` (Libre).* |
| `frameAnchor` | `string`<br />*Anclaje* | `"center"` | [cuadrícula de abajo](#anchor-frameanchor) | **Anclaje**<br />Lado al que se ancla el resultado.<br />*Se aplica cuando `frameMethod` = `source` (Origen) o `custom` (Libre) y `frameFit` = `none` (Ninguno (recorta)) o `contain` (Contener) o `cover` (Cubrir).*<br />*Anclaje* : Punto de una cuadrícula de 3 × 3, desde la esquina superior izquierda hasta la esquina inferior derecha. |

<a name="anchor-frameanchor"></a>

**Posiciones de `frameAnchor`**

| | Izquierda | Centro | Derecha |
| --- | --- | --- | --- |
| **Arriba** | `top-left`<br />Arriba a la izquierda | `top`<br />Arriba | `top-right`<br />Arriba a la derecha |
| **Medio** | `left`<br />A la izquierda | **`center`**<br />**En el centro** | `right`<br />A la derecha |
| **Abajo** | `bottom-left`<br />Abajo a la izquierda | `bottom`<br />Abajo | `bottom-right`<br />Abajo a la derecha |

## Ejemplos

### cURL

```bash
curl -X POST https://api.pixlub.com/v1/modules/resize \
  -H "X-API-Key: $PIXLUB_API_KEY" \
  -F in=@in.png \
  -F 'params={"size":{"width":50,"unit":"%"},"lockAspect":true,"dpi":300}'
```

### JavaScript

```js
import { openAsBlob } from 'node:fs'

const form = new FormData()
form.append('in', await openAsBlob('in.png'), 'in.png')
form.append('params', JSON.stringify({"size":{"width":50,"unit":"%"},"lockAspect":true,"dpi":300}))

const res = await fetch('https://api.pixlub.com/v1/modules/resize', {
  method: 'POST',
  headers: { 'X-API-Key': process.env.PIXLUB_API_KEY },
  body: form,
})
const result = await res.json()
const output = result.outputs.find((o) => o.key === 'out')
const image = await fetch(output.url) // lien signé, sans clé
```

### Python

```python
import json, os, requests

res = requests.post(
    "https://api.pixlub.com/v1/modules/resize",
    headers={"X-API-Key": os.environ["PIXLUB_API_KEY"]},
    files=[("in", open("in.png", "rb"))],
    data={"params": json.dumps({"size": {"width": 50, "unit": "%"}, "lockAspect": True, "dpi": 300})},
)
res.raise_for_status()
result = res.json()
output = next(o for o in result["outputs"] if o["key"] == "out")
print(output["url"])
```

### SDK Python

```python
import pixlub

client = pixlub.Client()  # PIXLUB_API_KEY, PIXLUB_BASE_URL
result = client.tools.run("resize", image="photo.png", params={"size": {"width": 50, "unit": "%"}, "lockAspect": True, "dpi": 300})
result.save(f"resize{result.extension}")
print(result.cost, result.credits_balance)
```

### SDK Go

```go
client, err := pixlub.NewClient() // PIXLUB_API_KEY, PIXLUB_BASE_URL
if err != nil {
    log.Fatal(err)
}
result, err := client.Tools.Run(ctx, "resize", pixlub.RunRequest{
    Image: pixlub.FromPath("photo.png"),
    Params: map[string]any{"size": map[string]any{"width": 50, "unit": "%"}, "lockAspect": true, "dpi": 300},
})
if err != nil {
    log.Fatal(err)
}
err = result.Save("resize"+result.Extension(), false)
```

## Salidas

Cada archivo devuelto lleva en `outputs` la clave de su salida (`key`): búsquela para encontrar el archivo que quiere en lugar de fiarse de su posición.

### 1 archivo

> **1 archivo** : Una sola imagen en `in`.

| key | Tipo | Formatos | Descripción |
| --- | --- | --- | --- |
| `out` | `image` | `PNG` | **Imagen(es)**<br />Imagen generada por el módulo.<br />Una sola imagen enviada: el archivo conserva la clave `out`. |

### Varios archivos

> **Varios archivos** : Varias imágenes en `in`, hasta 64: su número se deduce de los archivos enviados, usted no lo envía.

| key | Tipo | Formatos | Descripción |
| --- | --- | --- | --- |
| `out#n` | `image` | `PNG` | **Imagen(es)**<br />Imagen generada por el módulo.<br />Varias imágenes enviadas en `in`: un archivo por imagen, con las claves `out#0`, `out#1`…, en el orden de envío. |

## Respuesta

La respuesta enumera los archivos generados en outputs. Cada enlace está firmado y es válido durante una hora, sin clave de API; los archivos se eliminan al cabo de 24 horas.

```json
{
  "id": "e38dd247-5b1c-4c6e-9a0f-2f4d1a7c9b10",
  "module": "resize",
  "outputs": [
    {
      "key": "out",
      "name": "image",
      "url": "https://files.pixlub.com/r/e38dd247-5b1c-4c6e-9a0f-2f4d1a7c9b10_result.png?exp=1767268800&sig=…",
      "content_type": "image/png",
      "bytes": 184203
    }
  ],
  "expires_at": "2026-01-01T12:00:00Z",
  "credits": {
    "cost": 1,
    "balance": 190
  }
}
```

## Tipos

Los valores estructurados de los ajustes, detallados como clases: cada miembro con su tipo y, después, un ejemplo.

**Ejemplo de Size**

```json
{
  "width": 50,
  "unit": "%"
}
```

<a name="type-size"></a>

### Size

*Objeto*. Ancho y alto deseados, en una misma unidad.

| Miembro | Tipo | Descripción |
| --- | --- | --- |
| `width` | `number` | *opcional* · Ancho, en la unidad `unit`. `0` o ausente: el de la imagen, o el que conserva las proporciones cuando están bloqueadas y solo se indica `height`. |
| `height` | `number` | *opcional* · Alto, en la unidad `unit`. `0` o ausente: el de la imagen, o el que conserva las proporciones cuando están bloqueadas y solo se indica `width`. |
| `unit` | `"px" \| "%" \| "centimeters" \| "inches"` | *opcional* · `px`: en píxeles; `%`: en porcentaje del ancho (para `width`) y del alto (para `height`) de la imagen; `centimeters` e `inches`: longitudes de impresión, convertidas a píxeles mediante la resolución. Cada ajuste indica las unidades que admite; la primera, por defecto. |

**Ejemplo**

```json
{
  "width": 1280,
  "height": 720,
  "unit": "px"
}
```

## JSON Schema

El JSON Schema exacto de los ajustes, el que aplica la API para validar el campo params:

`GET /v1/modules/resize/schema`

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "size": {
      "title": "Size",
      "default": {
        "width": 0,
        "height": 0,
        "unit": "px"
      },
      "anyOf": [
        {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "width": {
              "type": "number",
              "minimum": 0,
              "maximum": 8000
            },
            "height": {
              "type": "number",
              "minimum": 0,
              "maximum": 8000
            },
            "unit": {
              "const": "px"
            }
          }
        },
        {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "width": {
              "type": "number",
              "minimum": 0,
              "maximum": 800
            },
            "height": {
              "type": "number",
              "minimum": 0,
              "maximum": 800
            },
            "unit": {
              "const": "%"
            }
          },
          "required": [
            "unit"
          ]
        },
        {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "width": {
              "type": "number",
              "minimum": 0,
              "maximum": 500
            },
            "height": {
              "type": "number",
              "minimum": 0,
              "maximum": 500
            },
            "unit": {
              "const": "centimeters"
            }
          },
          "required": [
            "unit"
          ]
        },
        {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "width": {
              "type": "number",
              "minimum": 0,
              "maximum": 200
            },
            "height": {
              "type": "number",
              "minimum": 0,
              "maximum": 200
            },
            "unit": {
              "const": "inches"
            }
          },
          "required": [
            "unit"
          ]
        }
      ]
    },
    "lockAspect": {
      "type": "boolean",
      "default": true
    },
    "dpi": {
      "type": "number",
      "minimum": 1,
      "maximum": 2400,
      "default": 300
    },
    "algorithm": {
      "title": "Algorithm",
      "default": "bilinear",
      "type": "string",
      "enum": [
        "bilinear",
        "nearest",
        "bicubic"
      ]
    },
    "frameMethod": {
      "title": "Method",
      "default": "module",
      "type": "string",
      "enum": [
        "module",
        "source",
        "custom"
      ]
    },
    "frameWidth": {
      "title": "Width",
      "type": "number",
      "minimum": 1,
      "maximum": 16384
    },
    "frameHeight": {
      "title": "Height",
      "type": "number",
      "minimum": 1,
      "maximum": 16384
    },
    "frameFit": {
      "title": "Fit",
      "default": "none",
      "type": "string",
      "enum": [
        "none",
        "contain",
        "cover",
        "stretch"
      ]
    },
    "frameAnchor": {
      "title": "Anchor",
      "default": "center",
      "type": "string",
      "enum": [
        "top-left",
        "top",
        "top-right",
        "left",
        "center",
        "right",
        "bottom-left",
        "bottom",
        "bottom-right"
      ]
    }
  }
}
```

## Errores

Ajuste fuera de rango, archivo ausente, créditos insuficientes: cada rechazo tiene su código HTTP.
