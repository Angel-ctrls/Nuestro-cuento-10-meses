# Nuestro pequeño cuento ♡ — versión con fotografías y regalo sorpresa

Las siete fotografías ya están conectadas mediante sus enlaces públicos de Google Drive usando el endpoint de miniaturas. Para que se vean, cada archivo debe tener el permiso «Cualquier persona con el enlace — Lector». Si alguna no carga, revisa ese permiso o descarga la imagen y colócala en `assets/fotos/`.

La música está integrada desde YouTube: «Barbie - The Nutcracker (Theme) [Audio]». Al pulsar «Abrir mi regalo» aparece el reproductor y se intenta iniciar la reproducción. Algunos navegadores pueden pedir que se toque Play en el reproductor; es una restricción normal de autoplay. La página no descarga ni aloja la canción.

La cajita sorpresa está al final, antes del último capítulo. Al tocarla se abre y revela un mensaje.

## Probar
Abre `index.html` en el navegador. Para servir localmente:
`python -m http.server 8000`
Visita `http://localhost:8000`.

## Publicar con GitHub Pages
1. Crea un repositorio público en GitHub.
2. Sube `index.html` y la carpeta `assets/`.
3. En Settings → Pages, elige Deploy from a branch, selecciona `main` y `/ (root)`.
4. Comparte el enlace generado.

Nota: las imágenes de Drive deben tener acceso público por enlace. Para una experiencia más confiable y rápida, lo ideal es subir las fotos a `assets/fotos/` dentro del repositorio.
