## Why

Los botones de WhatsApp del sitio siguen dirigiendo al número anterior del estudio. Actualizar el destino confirmado evita enviar consultas a un número desactualizado.

## What Changes

- Reemplazar el destino internacional de WhatsApp `5491156977905` por `5491144482735` en la configuración central y en la documentación institucional vigente.
- Mantener los enlaces de contacto como acciones de WhatsApp; el teléfono para llamadas no se agrega ni se considera confirmado por este cambio.
- Especificar que los botones publicados abren una conversación con el nuevo número.

## Capabilities

### New Capabilities
- `confirmed-whatsapp-destination`: define el número internacional confirmado utilizado por las acciones de WhatsApp del sitio.

### Modified Capabilities

## Impact

- `src/config/contact.ts`, enlaces generados por el componente reutilizable de WhatsApp, `README.md` y contexto vigente de `openspec/config.yaml`.
- Nueva especificación vigente en `openspec/specs/confirmed-whatsapp-destination/`.
