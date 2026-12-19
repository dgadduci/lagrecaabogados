# Google Search Console y Google Analytics 4

Esta guía corresponde al sitio institucional. El host canónico es `https://www.lagrecaabogados.com.ar` y el sitemap de producción es `https://www.lagrecaabogados.com.ar/sitemap-index.xml`.

## Google Search Console

La propiedad recomendada es **Domain** con el valor `lagrecaabogados.com.ar` (sin `https://`, sin `www` y sin ruta). Incluye las variantes con y sin `www` y requiere verificación DNS.

1. En Search Console, abre el selector de propiedades, elige **Añadir propiedad** y selecciona **Dominio**.
2. Ingresa `lagrecaabogados.com.ar` y copia el registro TXT de verificación que Google muestra.
3. En el proveedor DNS que administra la zona `.com.ar`, agrega ese TXT sin reemplazar ni borrar los registros existentes, en particular los que usa el correo.
4. Espera la propagación DNS y pulsa **Verificar** en Search Console. Si falla, confirma que el valor publicado coincide exactamente con el que entregó Google.
5. Abre **Sitemaps** dentro de la propiedad e ingresa `https://www.lagrecaabogados.com.ar/sitemap-index.xml`. Revisa luego el estado de lectura.

No guardes el TXT privado de verificación en Git, en este documento ni en el código. La URL raíz del sitio usa redirección al host `www`, y el sitemap enumera el host canónico.

## Google Analytics 4

El flujo web existente usa el ID de medición `G-P205TEQLKG`. La implementación lee `PUBLIC_GA4_MEASUREMENT_ID` solo durante una compilación de producción cuyo `SITE_URL` sea `https://www.lagrecaabogados.com.ar`. Si falta cualquiera de esas condiciones, no genera la etiqueta. No se requiere Google Tag Manager.

Antes de habilitar el ID en producción:

1. En Analytics, ve a **Administrador → Recogida y modificación de datos → Flujos de datos** y abre el flujo web `lagrecaabogados`.
2. En **Medición mejorada**, desactiva las opciones que agreguen eventos más allá de la vista de página. Google indica que estas opciones pueden enviar eventos de desplazamiento, clics salientes, búsquedas, videos y descargas automáticamente. La vista `page_view` estándar permanece disponible con la etiqueta.
3. En la sección **Ocultar datos** del flujo, mantén activa la redacción de correo electrónico. Activa también la redacción de parámetros de consulta de URL e incluye las claves que el estudio pueda usar para datos personales (por ejemplo, `email`, `correo`, `phone`, `telefono`, `name`, `nombre`, `message`, `mensaje` y `consulta`). Usa la vista previa de redacción para comprobar el resultado. La implementación además omite query y fragment de `page_location` y limita `page_referrer` al origen.
4. En Cloudflare Pages, abre la configuración del proyecto y agrega `PUBLIC_GA4_MEASUREMENT_ID=G-P205TEQLKG` únicamente a las variables de entorno de **Production**. No la agregues a **Preview**.
5. Cuando se autorice una publicación, la siguiente compilación de Production incluirá la etiqueta. En Analytics, verifica la recepción en el informe **Tiempo real**; Google advierte que la recepción puede demorar hasta 30 minutos.

La etiqueta no configura eventos personalizados ni adjunta nombres, correos, teléfonos, consultas o contenido de formularios. `page_location` omite query y fragment; `page_referrer` solo incluye el origen. También se desactivan Google Signals y la personalización de anuncios. Si se quita la variable de Production, la siguiente compilación deja de incluir la etiqueta. Cualquier cambio del tratamiento de datos o del aviso de privacidad debe ser revisado por el estudio antes de activar medición.

## Prueba local

- `npm run dev` no carga GA4 porque es desarrollo y no tiene el host de producción.
- Para revisar el build sin activar Analytics, compila sin `PUBLIC_GA4_MEASUREMENT_ID` y comprueba que `dist/` no contenga `googletagmanager.com/gtag/js` ni `G-P205TEQLKG`.
- Para inspeccionar la salida habilitada, compila con `SITE_URL=https://www.lagrecaabogados.com.ar` y `PUBLIC_GA4_MEASUREMENT_ID=G-P205TEQLKG`, y comprueba que cada página incluya una sola etiqueta. No abras ese build en el navegador si no quieres generar visitas de prueba en la propiedad de producción.
- Las vistas previas de Cloudflare deben mantener ausentes ambas variables de producción.

## Ayuda oficial

- [Añadir una propiedad de dominio en Search Console](https://support.google.com/webmasters/answer/34592)
- [Verificar la propiedad con DNS](https://support.google.com/webmasters/answer/9008080)
- [Enviar un sitemap](https://support.google.com/webmasters/answer/7451001)
- [Instalar la etiqueta de Google en un sitio](https://support.google.com/analytics/answer/14183469)
- [Activar o desactivar eventos de medición mejorada](https://support.google.com/analytics/answer/9216061)
- [Redacción de datos en GA4](https://support.google.com/analytics/answer/13544947)
