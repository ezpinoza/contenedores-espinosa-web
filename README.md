# Contenedores Espinosa · web temporal

Landing estática (HTML + CSS, sin dependencias ni compilación).

## Estructura
```
index.html      ← toda la página (textos, colores y estilos)
img/            ← logo, favicon y fotos (.webp)
fonts/          ← tipografía Lexend (local, sin Google Fonts)
```

## Cambios rápidos
- **Colores:** al principio del `<style>` en `index.html`, bloque `:root` (`--rosa: #E6007E`, etc.).
- **Textos:** buscar el texto directamente en `index.html`.
- **Teléfonos y correos:** buscar `657586618`, `606430351` o `@contenedoresespinosa.com` (aparecen en enlaces `tel:` y `mailto:` además del texto visible).
- **Fotos:** sustituir el archivo en `img/` con el mismo nombre (mejor en .webp, unos 1200 px de ancho).

## Publicar en el VPS
Primera vez:
```bash
sudo git clone https://github.com/ezpinoza/contenedores-espinosa-web.git /var/www/contenedoresespinosa
```
Cada actualización:
```bash
cd /var/www/contenedoresespinosa && sudo git pull
```
No hace falta recargar Nginx para cambios en estos archivos.
La carpeta `.git` no es accesible desde la web (ver bloque `location ~ /\.` en la config de Nginx).
