## Context

Ver `proposal.md` para la motivación y `specs/confirmed-whatsapp-destination/spec.md` para el contrato funcional. Los botones actuales derivan su enlace `wa.me` de una configuración central en dígitos internacionales. El número para llamadas permanece separado y sin confirmar.

## Goals / Non-Goals

**Goals:** actualizar el destino de todos los botones de WhatsApp y alinear la documentación vigente.

**Non-Goals:** agregar enlaces `tel:`, mostrar un número para llamadas, modificar textos de contacto o cambiar el mensaje inicial.

## Decisions

- Reemplazar el número central con `5491144482735`, usando el formato internacional de WhatsApp para el número argentino informado `1144482735`. Así todos los componentes conservan un único origen de configuración.
- Actualizar README y contexto OpenSpec vigente para evitar que futuras tareas reutilicen el número anterior. Mantener intactos cambios archivados anteriores como registro histórico.
- No modificar la construcción de URL del componente; ya codifica mensajes y agrega `wa.me` desde el dato central. No se agrega un enlace telefónico porque el alcance aprobado es actualizar el destino de contacto existente.

## Risks / Trade-offs

- Si el número comunicado no tiene WhatsApp activo, los botones abrirán un destino no disponible → verificar el número internacional presente en el HTML compilado antes de publicar.

## Migration Plan

No requiere migración de datos. La configuración nueva se incorpora en la próxima compilación estática. Para revertir, restaurar el número anterior en la configuración y documentación vigente.
