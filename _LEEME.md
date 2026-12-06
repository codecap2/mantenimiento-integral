# Mantenimiento Integral · mapa de la carpeta

Sitio del negocio de servicios (fontanería, electricidad, pintura e impermeabilización) en Aguascalientes y Jesús María. Publicado en GitHub Pages: https://codecap2.github.io/mantenimiento-integral/

## Páginas (raíz)
- `index.html` — portada, especialidades, cómo trabajamos, zona.
- `servicios.html` — lista de servicios con botones de WhatsApp.
- `trabajos.html` — galería de fotos con filtros y visor.
- `contacto.html` — WhatsApp, teléfono y zona de servicio.

## Estilos y comportamiento
- `css/estilos.css` — todos los estilos del sitio.
- `js/main.js` — menú, galería, visor, teléfono ofuscado, botones de WhatsApp.
- `js/efectos.js` — efectos y guiños (agua, patitos, llave, foco, rodillo, consola).

> Cache-busting: el CSS y los dos JS se cargan con `?v=<versión>` en las 4 páginas. Subir la versión en cada cambio que se publique.

## Imágenes
- `img/favicon.svg`, `img/iconos.svg` — ícono del sitio y set de íconos.
- `img/vista-previa.png` — tarjeta para compartir (1200×630).
- `img/trabajos/web/` — **fotos que usa la galería**: 16 trabajos, cada uno en versión grande y `-640`.
- `img/trabajos/originales/` — fotos originales de WhatsApp y un `.zip` (material de origen; en `.gitignore`, NO se publican).

## Apoyo (no se publica como página)
- `.claude/` — scripts de PowerShell (servidor local, optimizar fotos, publicar, generar QR), `launch.json` y notas de trabajo.

## Reglas de trabajo
Nada se publica a producción sin el "sí" de Capitán. Ver vista previa local primero, revisar en PC y teléfono. Más detalle en la memoria del proyecto.
