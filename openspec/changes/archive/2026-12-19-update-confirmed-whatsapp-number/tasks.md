## 1. Actualizar el destino vigente

- [x] 1.1 Cambiar la configuración central, README y contexto OpenSpec vigente a `5491144482735`, conservando como no confirmado el teléfono para llamadas. Verificación: actualizado en `src/config/contact.ts`, `README.md` y `openspec/config.yaml`; el número anterior se conserva solo en los cambios históricos archivados.

## 2. Verificar la experiencia publicada

- [x] 2.1 Ejecutar `npm run check`, `SITE_URL=https://www.lagrecaabogados.com.ar npm run build` y `npm run check:links`. Verificación: `check` pasó sin errores ni hints con Node 24.21.0; `build` generó 16 páginas; `check:links` revisó 16 HTML sin enlaces rotos; los 12 HTML con botones de WhatsApp enlazan a `wa.me/5491144482735` y ninguno usa el número anterior.

## 3. Sincronizar OpenSpec

- [x] 3.1 Sincronizar la capacidad `confirmed-whatsapp-destination` a las especificaciones vigentes. Verificación: el requisito con destino `5491144482735` está en `openspec/specs/confirmed-whatsapp-destination/spec.md`; `openspec validate --specs` pasó (6/6).
