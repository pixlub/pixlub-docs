# Huella de archivo

Calcular la huella SHA-256, SHA-1, SHA-512, MD5, CRC32 o BLAKE3 de un archivo y comprobar que coincide con la publicada.

**Categoría** : Archivos · **Identificador** : `fileHash`

## Dónde usarlo

- **[Página del módulo](https://pixlub.com/es/module/fileHash)** : Suelte sus archivos, ajuste y descargue: el módulo por sí solo, sin nada más.

## Uso

1. **Importar**

   Suelte uno o varios archivos, de cualquier tamaño: se leen por partes, sin salir de su dispositivo.

2. **Comprobar**

   Pegue la huella publicada, o suelte la lista que acompaña la descarga (SHA256SUMS, .sha256, .md5): cada archivo se marca como coincidente o no.

3. **Descargar**

   El informe se exporta en el formato de las herramientas de línea de comandos (sha256sum, md5sum).

## Ajustes

| Ajuste | Efecto |
| --- | --- |
| **Algoritmos** | Las huellas calculadas: SHA-256, SHA-1, SHA-512, MD5, CRC32, BLAKE3. |
| **Huella esperada** | Su algoritmo se deduce de su longitud; se calcula aunque no esté marcado. |

## Consejos

- Un clic en una huella la selecciona entera, lista para copiar.
- Prefiera SHA-256: MD5 y SHA-1 ya no protegen contra una falsificación deliberada.
