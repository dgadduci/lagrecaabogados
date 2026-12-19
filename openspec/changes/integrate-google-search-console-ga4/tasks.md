## 1. Prerrequisitos del estudio

- [x] 1.1 Crear y verificar la propiedad Domain `lagrecaabogados.com.ar` en Search Console agregando el TXT entregado por Google a la zona DNS, sin reemplazar otros TXT. Verificación: el estudio confirma que el TXT ya estaba publicado y Google completó la verificación DNS.
- [x] 1.2 Enviar `https://www.lagrecaabogados.com.ar/sitemap-index.xml` desde el informe Sitemaps. Verificación: el estudio confirma que ya envió el sitemap.
- [x] 1.3 Crear propiedad GA4 y flujo Web. Verificación: recibido el ID de medición `G-P205TEQLKG` en los detalles del flujo.
- [x] 1.4 Dejar desactivadas las opciones de Medición mejorada que generen eventos adicionales a la vista de página y configurar la redacción de correo y parámetros sensibles. La URL raíz del flujo puede mantenerse porque redirige al host canónico. Verificación: el estudio confirma que desactivó los eventos adicionales y configuró la redacción.
- [x] 1.5 El estudio confirma que revisó y aprobó la privacidad para la medición prevista. Verificación: confirmación recibida; cualquier cambio del aviso sigue sujeto a aprobación del estudio.
- [x] 1.6 Configurar `PUBLIC_GA4_MEASUREMENT_ID=G-P205TEQLKG` en el entorno Production de Cloudflare Pages, sin añadirlo a Preview. Verificación: el estudio confirma que guardó la variable en Production.

## 2. Integración del sitio

- [x] 2.1 Añadir una guía operativa con pasos de configuración, el sitemap canónico y el requisito de no guardar el token TXT en el repositorio. Verificación: la guía indica el sitemap existente `https://www.lagrecaabogados.com.ar/sitemap-index.xml`, pasos de TXT sin reemplazar otros registros, y no contiene tokens.
- [x] 2.2 Incorporar GA4 en el layout común condicionado al ID válido y al host canónico de producción, sin parámetros con datos personales ni eventos personalizados. Verificación: el build con ID válido incluyó exactamente una etiqueta en cada una de 16 páginas; los builds sin ID y de preview no contienen la etiqueta.
- [x] 2.3 Ejecutar `npm run check`, builds con y sin ID de GA4 y `npm run check:links`; revisar el sitemap y el HTML generado. Verificación: `npm run check` pasó sin errores, warnings ni hints; los builds generaron 16 páginas y sitemap canónico; `npm run check:links` revisó 16 HTML sin enlaces rotos.
- [ ] 2.4 Tras la publicación autorizada y una vez configurada la variable de Production, confirmar visitas en Realtime y ausencia del tag en Preview.
