# Portafolio web — Alfonso Magallón / Meracho

Sitio estático responsive, sin dependencias de JavaScript externas. Preparado para GitHub Pages.

## Archivos
- `index.html`: estructura y contenido base.
- `styles.css`: diseño, responsive y animaciones.
- `script.js`: catálogo de proyectos, navegación y vistas de detalle.
- `images/`: coloca aquí los recursos gráficos respetando exactamente los nombres de archivo indicados.

## Antes de publicar
1. Copia todas tus imágenes, GIFs y videos a `images/`.
2. Completa las dos rutas pendientes del proyecto Nike en `script.js`:
   - `cover: null` por `cover: "images/TU_PORTADA.ext"`
   - el primer `null` de `media` por `"images/TU_ILUSTRACION.ext"`
3. Los enlaces de contacto ya están configurados con el correo, Instagram y WhatsApp indicados en las especificaciones. Verifica que sigan siendo los datos que deseas publicar.
4. Verifica que existan `images/1.png` (logo) y `images/2.jpg` (foto de perfil).
5. Sube el contenido del proyecto a tu repositorio y activa GitHub Pages desde Settings → Pages → Deploy from a branch → `main` / root.

## Notas
- Las rutas son relativas, por lo que funciona en un repositorio de GitHub Pages bajo `usuario.github.io/nombre-repo/`.
- Los videos MP4 se muestran en bucle, silenciados y en reproducción automática.
- En escritorio, la galería se limita a 1120px y las secuencias de proyecto a 860px para mantener aire lateral y facilitar la apreciación de las piezas.
- El proyecto Nike tiene dos rutas pendientes porque el material original no especificaba nombres de archivo.
- Si falta una portada, el sitio muestra un aviso en lugar de romper el diseño. Los medios inexistentes dentro del detalle se omiten.
- Las tipografías se cargan desde Google Fonts; si no hay conexión, se usan fuentes de respaldo.
