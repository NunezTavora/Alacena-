# Despensa y nevera

App web (PWA) para llevar el control de los alimentos de la nevera, la alacena y el congelador, con su fecha de caducidad.

- Añade alimento, lugar y fecha de caducidad.
- Lista ordenada por caducidad, con colores (verde / naranja ≤3 días / rojo caducado).
- Aviso del día antes: botón 📅 que crea un evento de calendario a las 9:00 con alarma.
- Aviso dentro de la app (y notificación) al abrirla si algo caduca mañana.
- Exportar / importar la lista en JSON para compartirla.
- Los datos se guardan en el móvil (no hay servidor).

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (público).
2. Sube los 5 archivos: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`.
3. En el repositorio: Settings → Pages → Source: "Deploy from a branch" → rama `main`, carpeta `/ (root)` → Save.
4. En un minuto tendrás la dirección `https://TU-USUARIO.github.io/NOMBRE-REPO/`.
5. Ábrela en Android con Chrome → menú ⋮ → "Instalar aplicación" / "Añadir a pantalla de inicio".
