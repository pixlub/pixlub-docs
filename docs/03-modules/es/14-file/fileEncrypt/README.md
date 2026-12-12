# Cifrar un archivo

Proteger cualquier archivo con una contraseña en AES-256 (ZIP, 7z, OpenPGP, PDF protegido o el archivo cifrado tal cual), o descifrarlo, en el navegador.

**Categoría** : Archivos · **Identificador** : `fileEncrypt`

## Dónde usarlo

- **[Página del módulo](https://pixlub.com/es/module/fileEncrypt)** : Suelte sus archivos, ajuste y descargue: el módulo por sí solo, sin nada más.

## Uso

1. **Importar**

   Suelte los archivos que desea proteger. Un archivo protegido soltado solo (ZIP, 7z, .gpg o PDF) pasa al modo Descifrar.

2. **Elegir una contraseña**

   Escríbala en los ajustes; ni ella ni los archivos salen de su dispositivo.

3. **Descargar**

   El botón abre la ventana de exportación: elija el formato, y los archivos se cifran en ese momento.

## Formatos

| Formato | Resultado | Se abre con |
| --- | --- | --- |
| **ZIP cifrado** | Un archivo `.zip` en AES-256 | 7-Zip, WinRAR, The Unarchiver, Pixlub |
| **7z** | Un archivo `.7z` en AES-256, con los nombres cifrados | 7-Zip, WinRAR, Keka, Pixlub |
| **OpenPGP** | Un archivo `.gpg` por archivo, que conserva su nombre | GnuPG, Kleopatra, GPG Suite, Pixlub |
| **PDF protegido** | El PDF sigue siendo un PDF (solo si todos los archivos son PDF) | Cualquier lector de PDF |

## Ajustes

| Ajuste | Efecto |
| --- | --- |
| **Acción** | Cifrar los archivos o descifrar el archivo soltado. |
| **Método** | Archivo protegido (formatos de arriba) o Manual (bytes cifrados tal cual). |
| **Contraseña** | Para un ZIP: letras sin tilde, cifras y signos comunes. |
| **Nombre del archivo** | Nombre del ZIP o del 7z; por defecto, el del primer archivo. |
| **Ocultar los nombres** | En la ventana de exportación, para un ZIP: guarda los archivos en un segundo ZIP cifrado. |

## Modo manual

Se cifra el propio archivo, sin archivo comprimido alrededor: una imagen `.png` pasa a ser `image.png.enc` (o conserva su nombre), y un archivo cifrado en otro lugar se descifra con los mismos ajustes.

| Ajuste | Efecto |
| --- | --- |
| **Algoritmo** | AES-GCM (comprueba que nada ha cambiado, recomendado), AES-CBC o AES-CTR. |
| **Clave** | Contraseña (derivada con PBKDF2) o clave hexadecimal de 32 o 64 caracteres. |
| **Tamaño de clave, iteraciones, hash** | Ajustes de PBKDF2: 256 bits, 600 000 iteraciones y SHA-256 por defecto. |
| **Disposición** | Encabezado: sal e IV antes de los datos. OpenSSL: compatible con `openssl enc -pbkdf2` (CBC o CTR). Bruto: solo datos, sal e IV anotados en un archivo de texto aparte. |
| **Conservar el nombre del archivo** | Sin esta casilla, se añade `.enc` al nombre; se quita al descifrar. |

Un archivo creado por `openssl enc` se reconoce al importarlo y pasa solo al modo manual, disposición OpenSSL. Para leerlo en la línea de comandos: `openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -md sha256 -in image.png.enc -out image.png`.

## Consejos

- El ZIP integrado de Windows (el Explorador) no sabe abrir AES-256: use 7-Zip o WinRAR.
- Sin la contraseña los archivos ya no se pueden abrir: guárdela en un lugar seguro.
