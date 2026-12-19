## Context

Ver `proposal.md` para la motivación y `specs/homepage-office-photography/spec.md` para el contrato visual. El hero existente usa una columna de texto y otra con `BrandLogo`; el logo compartido del encabezado y pie usa ese componente en otras variantes.

## Goals / Non-Goals

**Goals:** aprovechar el archivo fotográfico entregado, conservar el flujo de imágenes de Astro y dar al hero un encuadre cuidado en móvil y escritorio.

**Non-Goals:** modificar contactos, editar el contenido del cartel, cambiar el logo compartido o añadir JavaScript/dependencias.

## Decisions

- Incluir la foto como recurso en `src/assets/` e importarla en la portada para que Astro produzca una versión optimizada local. Alternativa: `public/` conservaría la imagen sin el procesamiento de assets de Astro.
- Usar `<Image>` con texto alternativo descriptivo y dimensiones reservadas; aplicar `object-fit: cover`, radio moderado y una sombra suave en el bloque del hero. Un degradado superpuesto fuerte podría falsear los colores y detalles de la fachada, por eso se evita.
- En móvil, apilar texto e imagen y limitar la altura visible con un encuadre centrado hacia el edificio; en escritorio mantener el esquema de dos columnas.

## Risks / Trade-offs

- El cartel incluye un teléfono no confirmado y texto visualmente generado/estilizado → no se replica en texto HTML ni se enlaza como contacto; la fotografía se conserva como imagen documental proporcionada.
- El recorte puede ocultar parte de la fachada en pantallas angostas → reservar una relación de aspecto amplia y ajustar el punto focal mediante CSS.

## Migration Plan

No requiere migración de datos. La compilación estática emitirá el recurso optimizado junto a la portada. Para revertir, restaurar el bloque del logo del hero y retirar el recurso importado.
