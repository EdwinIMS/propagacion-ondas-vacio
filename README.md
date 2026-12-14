# Propagación de ondas en el vacío — despliegue en Render

Página educativa interactiva (simulador E/H, teoría, espectro, calculadora y quiz)
en un solo `index.html`, sin dependencias de servidor.

## Cómo desplegar en Render (gratis)

1. Sube esta carpeta a un repositorio de GitHub (puede ser público o privado).
2. En https://render.com inicia sesión y pulsa **New + → Static Site**.
3. Conecta el repositorio.
4. Configura:
   - **Name:** `propagacion-ondas-vacio`
   - **Branch:** `main`
   - **Build Command:** `echo "Pagina estatica: no requiere compilacion"`
   - **Publish Directory:** `.`
5. Pulsa **Create Static Site**. Render te dará una URL pública
   `https://propagacion-ondas-vacio.onrender.com` (o similar si el nombre está ocupado).

El archivo `render.yaml` incluido permite también desplegar con
**New + → Blueprint** apuntando al mismo repositorio.

Cada vez que actualices `index.html` en GitHub, Render redespliega solo.
