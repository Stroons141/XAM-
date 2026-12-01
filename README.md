# XAMÁ – Chiapas specialty coffee

Sitio estático de un solo archivo (`index.html`): todo el CSS, JS, imágenes y videos van incrustados. No requiere compilar nada.

## Publicar con GitHub Pages
1. Crea un repositorio en GitHub (por ejemplo `xame`).
2. Sube `index.html` y este `README.md` a la rama `main`.
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. En 1–2 minutos la página queda en `https://TU-USUARIO.github.io/xame/`.

## Antes de dar el enlace a clientes
- **Formulario:** en `index.html`, busca `CFG` y cambia `endpoint:"https://formspree.io/f/YOUR_ID"` por tu endpoint real de Formspree. Mientras diga `YOUR_ID`, el formulario no envía.
- **Dominio y QR:** los QR de las etiquetas y los metadatos apuntan a `https://xame.co.th`. Si publicas primero en `github.io`, esos enlaces no llevarán a esa dirección. Cambia `site` y `trace` en `CFG`, o conecta tu dominio (Settings → Pages → Custom domain).
- **Datos por confirmar:** busca `TODO-confirm` en `index.html` (Incoterm, descuentos, variedades, niveles del Club).
