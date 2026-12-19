## Purpose

Facilita que el titular configure Search Console para el dominio institucional y que Google reciba el sitemap correspondiente al host canónico.

## ADDED Requirements

### Requirement: Alta de Search Console mediante propiedad de dominio
La guía operativa SHALL identificar `lagrecaabogados.com.ar` como la propiedad de dominio para Search Console, indicar la verificación mediante el registro TXT que Google entrega y especificar el sitemap canónico `https://www.lagrecaabogados.com.ar/sitemap-index.xml`. El token TXT individual SHALL permanecer fuera del repositorio.

#### Scenario: El titular completa el alta
- **WHEN** el titular agrega la propiedad de dominio, publica el TXT entregado por Google en el DNS y completa la verificación
- **THEN** puede enviar a Search Console el sitemap canónico del sitio y Google puede informar su estado de lectura
