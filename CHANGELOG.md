# Registro de cambios

Todos los cambios notables de Zavitar se documentan en este archivo.

## [0.6.0] - 2026-12-09

### Añadido
- Una sola ventana «Editar» con modos: Recortar y fondo, Luz y color, Anotar, Censurar y Datos. Nada se aplica hasta «Guardar»; deshacer y rehacer en todos los modos.
- Luz y color: exposición, brillo, contraste, altas luces, sombras, blancos, negros, gamma, temperatura y tinte, con respuesta inmediata.
- Anotar: flecha, rectángulo, óvalo, línea, trazo libre, resaltador, texto y números, en 6 colores y 3 grosores; se pueden mover, cambiar de tamaño y borrar hasta guardar.
- Censurar: bloque negro, pixelado grueso o desenfoque fuerte en zonas rectangulares u ovaladas; el resultado no conserva la miniatura oculta del original.
- Datos: ver y quitar la ubicación, la cámara, la fecha, la descripción y el autor; cambiar la fecha, la descripción y el autor. También «Datos de la foto…» en el menú del Explorador.
- Collage con 2 a 9 fotos: plantillas, proporción, separación, esquinas y fondo.
- Leer código: muestra el texto de los códigos QR de una foto; «Abrir enlace» solo para enlaces web y enseñando el dominio real.

### Cambiado
- «Quitar ubicación» también la quita del XMP, de los textos de PNG y de la segunda imagen que guardan algunas cámaras.
- Al guardar una foto editada se quitan la miniatura oculta y los datos internos de la cámara.

## [0.5.1] - 2026-12-09

### Cambiado
- Ajustes rediseñados: ventana ancha con menú lateral de seis secciones (Apariencia y rueda, Conversión y salida, Formatos, Atajos y sistema, Avisos y respaldo, Historial), tarjetas y guardado al instante. Muestra la memoria que usa Zavitar.
- Menú de la bandeja reducido a «Tecla: Mayús (Shift)», «Ajustes…» y «Salir»; idioma, iniciar con Windows, pausar, historial, guía y estado del sistema pasan a Ajustes.
- La tecla para mostrar la rueda se llama «Mayús (Shift)» en español.

## [0.5.0] - 2026-11-30

### Añadido
- Rueda de herramientas con abanico: botones siempre en el mismo sitio por tipo de archivo; lo que no sirve se ve apagado y dice por qué.
- Elegir peso… (no pasa de ese peso) para imágenes, PDF, audio y video, y Elegir medida… para imágenes.
- Comprimir poco, medio o fuerte también en audio y PDF.
- Editar audio: cortar, quitar silencios, tapar con un pitido, escuchar, mono y volumen por lado.
- Editar video: cortar, encuadre, velocidad, dividir en partes y guardar una imagen.
- Organizar páginas de un PDF: reordenar, quitar y separar en varios PDF.
- Unir videos.
- Formatos AIFF, WMA y WMV.

### Cambiado
- Unir PDF abre una lista para elegir el orden antes de unir.
- «Cortar video» pasa a ser «Editar video».

## [0.4.1] - 2026-11-29

### Corregido
- Con varios videos, el aviso dice «Un archivo a la vez» (antes decía «imagen»).
- Si pides una herramienta mientras se prepara la ventana de cortar video, te avisa que se está abriendo en vez de no hacer nada.
- Una marca de agua con una letra que ninguna fuente puede dibujar da un error claro en vez de salir sin esa letra.
- Cerrar o volver a abrir la guía mientras la práctica convierte ya no borra su carpeta a medias.
- La ventana de cortar video siempre llega a abrirse aunque falle la lectura de la duración.
- Uso de memoria más estable en sesiones largas (tareas internas terminadas se liberan).

### Cambiado
- Guía: al terminar la práctica, el texto lo celebra en vez de repetir la instrucción, y la animación deja leer el formato sobre el que pasa la foto.

## [0.4.0] - 2026-11-29

### Añadido
- Guía de 4 pasos en el primer arranque, con práctica sobre una foto de ejemplo; se vuelve a ver desde la bandeja.
- Editar fotos: recorte con proporciones, fondo, margen, esquinas redondeadas y sombra, con vista previa en vivo.
- Preparar para compartir: sin ubicación ni datos de la cámara, a 2048 o 1280 px, con marca de agua opcional.
- Cortar video por inicio y fin, con corte preciso.
- Unir dos o más PDF en uno.
- Aviso de versión nueva (como mucho una vez al día; solo envía el nombre y la versión de la app; se apaga en Ajustes).

### Cambiado
- Los textos dicen «Mantén pulsada» la tecla en lugar de «pulsa».

## [0.3.0] - 2026-11-14

### Añadido
- Herramientas por tipo de archivo, en un anillo que se abre desde la rueda: imagen (reducir, tamaños, comprimir, quitar metadatos, rotar, voltear, grises, aplanar transparencia), PDF (comprimir, quitar metadatos), audio (comprimir, normalizar, mono, quitar metadatos y carátula) y vídeo (comprimir, para WhatsApp/Discord, 1080p/720p, quitar audio, extraer audio, quitar metadatos, GIF).
- Menú del Explorador «Convertir con Zavitar» (por usuario, sin administrador).
- Historial de las últimas 50 conversiones en la bandeja, con abrir y deshacer (a la Papelera de reciclaje).
- Ajustes: formatos visibles y su orden, tecla de activación y modo «mantener pulsada», atajo para pausar, calidad JPG y MP3, acción sobre el original, quitar metadatos siempre, sonido, aviso de lotes, contraste alto, exportar e importar ajustes.
- Primer arranque de 3 pasos, aviso de extensión que no coincide y «copiar diagnóstico».

## [0.2.0] - 2026-10-28

### Añadido
- Apariencia: tema de la interfaz **Automático** (sigue al modo claro u oscuro de Windows), **Oscuro** o **Claro**, y transparencia de la rueda ajustable. Se abre desde la bandeja.
- Ventana de **Ajustes** desde la bandeja: calidad de conversión (**Alta**, **Equilibrada** o **Ligera**), carpeta de salida, plantilla de nombre de archivo y formato favorito de la rueda.
- Pausar y reanudar la activación de la rueda desde la bandeja (los trabajos ya iniciados siguen su curso).
- Botón **Cancelar** en la ventana de progreso.
- Aviso al terminar con el botón «mostrar en la carpeta».
- PDF a imágenes: todas las páginas en una carpeta, o solo un rango de páginas.
- Varias imágenes en un solo PDF.
- DOCX a texto, PDF a DOCX (solo texto) y DOCX a PDF (requiere Microsoft Word instalado).
- Soltar una carpeta entera sobre la rueda: se convierten los archivos que contiene.

## [0.1.0] - beta inicial

Primera versión pública (beta).

### Añadido
- Conversión de archivos arrastrando un archivo, pulsando Mayús y eligiendo el formato en la rueda; la copia convertida aparece junto al original.
- Conversión de imágenes, audio, vídeo y PDF mediante FFmpeg y PDFium (opcionales; sin ellos esos formatos no aparecen en la rueda).
- Soporte de HEIC con las extensiones HEIF/HEVC de Microsoft Store (opcional).
- Icono en la bandeja con «Estado del sistema» y «Iniciar con Windows».
- Comprobación del sistema con `zavitar.exe --check` (códigos de salida 0, 1 y 2).
- Instalador de doble clic (por usuario, sin administrador) y paquete portátil `.zip` con `install.ps1` y `uninstall.ps1`.

### Limitaciones conocidas
- Un PDF de varias páginas convertido a imagen genera solo la primera página.
- Los GIF, WebP y AVIF animados, y los TIFF de varias páginas, se convierten a partir del primer fotograma o página.
- Los instaladores no están firmados con certificado de código: Windows SmartScreen mostrará un aviso.
- Solo Windows 10 (1809 o posterior) y Windows 11, de 64 bits.
