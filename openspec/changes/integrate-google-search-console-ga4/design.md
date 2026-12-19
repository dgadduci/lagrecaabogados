## Context

Ver `proposal.md` y las capacidades `google-search-console-setup` y `google-analytics-4-measurement`. El sitio ya genera canonical, `robots.txt` y `sitemap-index.xml` solo cuando la compilación usa `SITE_URL`; las vistas previas se compilan sin ese dominio.

## Goals / Non-Goals

**Goals:** facilitar el alta de Search Console sin guardar tokens de verificación en Git; añadir una etiqueta GA4 única, controlada por configuración de producción; limitar la medición inicial a vistas de página y documentar las tareas de alta.

**Non-Goals:** crear las cuentas de Google en nombre del estudio, editar DNS de Cloudflare, incorporar Google Tag Manager, seguimiento de formularios o eventos personalizados, texto legal no aprobado, ni un banner de consentimiento de diseño aún no definido por el estudio.

## Decisions

- Usar la propiedad Search Console de tipo **Domain** `lagrecaabogados.com.ar`, con verificación TXT en DNS. Cubre el host `www` y los protocolos sin insertar un token de verificación en el código. El sitemap que se informará es `https://www.lagrecaabogados.com.ar/sitemap-index.xml`, ya generado en la compilación de producción.
- Instalar el Google tag de GA4 en el layout compartido para cubrir todas las rutas estáticas, usando el ID `G-...` como única configuración necesaria. No usar Google Tag Manager porque el alcance inicial requiere solo medición básica y el proyecto evita dependencias y capas innecesarias.
- Condicionar el tag al `PUBLIC_GA4_MEASUREMENT_ID` válido y al `SITE_URL` canónico `https://www.lagrecaabogados.com.ar`. Así no se filtra medición a desarrollo, previews ni builds sin dominio de producción.
- No configurar eventos personalizados ni incorporar valores de formularios, consultas, teléfonos o correos en Analytics. Antes de definir el valor de producción, el estudio revisará el aviso de privacidad y decidirá con asesoramiento jurídico el tratamiento de consentimiento aplicable. No se presume una conclusión legal.
- En la configuración del Google tag, enviar `page_location` sin query ni fragment y `page_referrer` solo como origen; desactivar Google Signals y personalización de anuncios. En GA4 se recomienda mantener la redacción de correo activa y configurar también las claves de parámetros que puedan transportar datos personales.
- Documentar pasos de alta, permisos y valores requeridos en `docs/google-measurement.md`. El titular realiza las acciones de cuenta y DNS; al equipo de implementación solo se comparte el ID `G-...`, nunca credenciales de Google.

## Risks / Trade-offs

- Bloqueadores de anuncios, navegador o consentimiento pueden impedir la carga → la ausencia de datos no afecta navegación, SEO ni el renderizado estático.
- Un token TXT mal copiado impide verificar Search Console → copiar el token entregado por Google sin sobrescribir otros TXT y comprobar la verificación en la consola.
- Activar GA4 sin revisar transparencia y tratamiento de datos puede ser inadecuado → dejar el ID de producción sin configurar hasta que el estudio confirme la revisión y decisión correspondiente.

## Migration Plan

Search Console se habilita al publicar el TXT y enviar el sitemap; no requiere cambiar el sitio. GA4 permanece desactivado hasta que el ID se configure en el entorno Production de Pages tras la revisión del estudio. La reversión consiste en quitar el ID de producción, lo que elimina el tag en la siguiente compilación.
