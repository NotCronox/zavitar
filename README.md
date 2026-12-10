# Zavitar

**Convierte cualquier archivo con un arrastre.** Programa gratuito para Windows (beta 0.6).

Arrastra un archivo, mantén pulsada **Mayús (Shift)** y suéltalo sobre el formato que necesitas en la rueda que aparece junto al cursor. Zavitar guarda la copia junto al original: sin abrir programas y sin subir nada a internet. La primera vez, una guía corta te enseña el gesto.

Página del programa: <https://rasec-dev.pages.dev/zavitar/>

## Descargar

Ve a [Releases](https://github.com/NotCronox/zavitar/releases/latest) y baja **`Zavitar-Setup-0.6.0.exe`**: doble clic y listo. Se instala solo para tu usuario, sin permisos de administrador.

También hay una versión portable (`Zavitar-0.6.0-win-x64.zip`) con scripts de instalación. Los hashes SHA256 están en `SHA256SUMS.txt`:

```powershell
Get-FileHash -Algorithm SHA256 .\Zavitar-Setup-0.6.0.exe
```

> Zavitar aún no tiene firma digital (es una beta). Windows puede mostrar «Windows protegió tu PC»: elige **Más información → Ejecutar de todos modos**. Algunos antivirus pueden avisar porque usa un gancho de teclado y ratón para detectar el arrastre.

## Requisitos

- Windows 10 (1809 o posterior) u 11, de 64 bits. No necesitas nada más.
- Opcional: las extensiones «HEIF» y «HEVC» de Microsoft Store para fotos HEIC; un codificador H.264 del equipo para video a MP4 (en ediciones N de Windows, el Media Feature Pack).

## Qué hace

- **Convertir** imágenes (JPG, PNG, WEBP, HEIC, AVIF, TIFF, BMP, GIF, SVG como origen), PDF (a PNG/JPG por páginas, a TXT, a DOCX solo texto, imágenes a PDF), DOCX (a TXT, a PDF con Word), audio (MP3, M4A, WAV, FLAC, OGG, OPUS, AIFF, WMA) y video (MP4, MKV, WEBM, MOV, AVI, WMV, GIF, extraer audio).
- **Herramientas** en un anillo de la rueda, con los botones siempre en el mismo sitio y abanicos de opciones: comprimir, medidas, rotar, quitar metadatos, normalizar audio, video para WhatsApp/Discord y más.
- **Nuevo en la 0.6, editor de fotos completo:** recorte y fondo, luz y color, anotar (flechas, formas, texto, números), censurar (bloque, pixelado, desenfoque), ver y quitar los datos ocultos (ubicación, cámara, fecha), collage de 2 a 9 fotos y leer códigos QR.
- Preparar fotos para compartir (sin ubicación, más pequeñas, con marca de agua opcional); unir PDF eligiendo el orden.
- Editar audio (cortar, quitar silencios, pitido, mono) y video (cortar, encuadre, velocidad, dividir, guardar una imagen), organizar páginas de un PDF, unir videos, y elegir el peso o la medida exactos.
- Menú «Convertir con Zavitar» en el Explorador, historial con deshacer y ajustes.

## Limitaciones de la beta

- No funciona al arrastrar desde aplicaciones ejecutadas como administrador.
- De DOCX a PDF hace falta Microsoft Word. Todavía no convierte EPUB.
- HEIC necesita las extensiones de Microsoft Store (reinicia Zavitar tras instalarlas).

## Privacidad

Todo se procesa en tu equipo: tus archivos nunca se suben. Zavitar no recoge datos. Lo único que hace en internet es leer, como mucho una vez al día, `https://rasec-dev.pages.dev/zavitar/version.json` para avisarte de versiones nuevas; esa petición solo lleva el nombre y la versión del programa. Se apaga en Ajustes → Actualizaciones.

## Licencias

Zavitar es gratuito y se ofrece tal cual, sin garantía (ver `LICENSE.txt`). Incluye **FFmpeg como programa independiente bajo licencia GPL** y otras librerías con sus propias licencias; los avisos y la oferta de código fuente de FFmpeg están en la carpeta `licenses` de la instalación y del zip.

Código fuente de FFmpeg: en cada release, `Zavitar-<versión>-ffmpeg-source.zip`; o bajo pedido a **cogjo0729@gmail.com**.

## English

Zavitar is a free Windows tray app (beta 0.6) that converts files by drag-and-drop: drag a file, hold Shift, drop it on a format in the wheel next to the cursor. It also edits photos (crop and background, light and color, annotations, censoring, viewing and removing hidden data), makes collages, reads QR codes, prepares photos for sharing (no location data, smaller, optional watermark), edits audio and video (cut, crop, speed, split), organizes PDF pages, merges PDFs and videos, and compresses to an exact weight or size. Everything runs locally; files are never uploaded. The only network request is a daily check of `version.json` on the product page for new versions (it sends only the app name and version, and can be turned off in Settings). Download `Zavitar-Setup-0.6.0.exe` from [Releases](https://github.com/NotCronox/zavitar/releases/latest). Requires Windows 10 (1809+) or 11, 64-bit. Not code-signed yet, so Windows SmartScreen may warn. FFmpeg is bundled as a separate GPL program; FFmpeg source is available on request at cogjo0729@gmail.com.
