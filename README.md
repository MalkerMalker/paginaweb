# MarineCode — Sitio Web

Sitio web corporativo de **MarineCode** (desarrollo de software a medida e infraestructura de redes), optimizado como sitio estático para desplegar directamente en **Cloudflare Pages**.

## Estructura

- `index.html` — Sitio completo con HTML semántico, CSS y JavaScript embebidos (sin dependencias de build).
- `favicon.svg` — Ícono geométrico minimalista de la marca.

## Despliegue en Cloudflare Pages

1. Ingresa a tu panel de Cloudflare → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Selecciona el repositorio `MalkerMalker/paginaweb`.
3. Configuración de compilación:
   - **Framework preset**: `None`
   - **Build command**: *(dejar vacío)*
   - **Build output directory**: `/`
4. Haz clic en **Save and Deploy**.

Cada `git push` a la rama `main` actualizará el sitio automáticamente.
