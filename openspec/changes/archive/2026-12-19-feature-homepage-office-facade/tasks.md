## 1. Recurso y presentación

- [x] 1.1 Incorporar la fotografía proporcionada como recurso local de la portada. Verificación: confirmado `src/assets/branding/frente-estudio.png` y su importación en Astro.
- [x] 1.2 Reemplazar el logo grande del hero por una imagen accesible con tratamiento visual discreto y diseño adaptable. Verificación: revisados el marcado y los estilos para móvil/escritorio; el número de la foto no se añadió como contacto.

## 2. Verificación

- [x] 2.1 Ejecutar `npm run check`, `npm run build` y `npm run check:links`; revisar el diff y el estado Git. Verificación: `check` pasó sin errores, warnings ni hints con Node 24.21.0; `build` generó 16 páginas y optimizó la foto de 1,994 kB a 176 kB; `check:links` revisó 16 HTML sin enlaces rotos; `git diff --check` pasó.
