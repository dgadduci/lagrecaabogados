## Why

El sitio ya publica canonical, `robots.txt` y un sitemap estático, pero todavía no tiene una propiedad de Search Console ni una medición de visitas en GA4. Configurarlos permitirá revisar la indexación y el rendimiento orgánico, además de entender el uso general del sitio.

## What Changes

- Preparar la propiedad de dominio de Google Search Console para `lagrecaabogados.com.ar`, verificada por DNS, y registrar el sitemap canónico existente.
- Incorporar Google Analytics 4 mediante un ID de medición de la propiedad web, habilitado solo en la compilación de producción.
- Mantener la medición desactivada en desarrollo y vistas previas si no se configura explícitamente.
- Evitar enviar información personal identificable a Analytics y dejar la activación de producción sujeta a la revisión de privacidad del estudio.
- No agregar Google Tag Manager, píxeles publicitarios, conversiones ni eventos personalizados en este alcance.

## Capabilities

### New Capabilities
- `google-search-console-setup`: establece la propiedad de dominio verificada por DNS y el uso del sitemap canónico del sitio.
- `google-analytics-4-measurement`: define la carga controlada y de mínima recolección de la etiqueta GA4.

### Modified Capabilities

## Impact

- Layout Astro compartido y configuración de compilación de producción para la etiqueta GA4.
- Search Console y DNS de Cloudflare requieren acciones del titular fuera del código. El sitio ya genera `https://www.lagrecaabogados.com.ar/sitemap-index.xml` en producción.
- Antes de activar la medición, el estudio debe crear las propiedades, compartir el ID `G-...` de GA4 y confirmar la revisión de su aviso de privacidad y la decisión sobre consentimiento.
- No se incorporan dependencias ni servicios de backend.
