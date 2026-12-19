## Purpose

Permite medir visitas generales del sitio con GA4 de forma configurable, limitando la carga al entorno de producción y evitando recopilar información personal identificable.

## ADDED Requirements

### Requirement: Medición GA4 configurable solo para producción
El sitio SHALL cargar una única etiqueta de GA4 en las páginas de producción del host canónico cuando exista un ID de medición válido para el flujo web. Si el ID no está configurado, el sitio SHALL NOT cargar la etiqueta ni enviar solicitudes de medición. El comportamiento SHALL NOT habilitar medición en desarrollo ni en vistas previas.

#### Scenario: ID de medición configurado para producción
- **WHEN** una compilación de producción del host canónico incluye el ID de medición GA4 válido
- **THEN** cada página publicada carga la etiqueta una sola vez y GA4 puede recibir vistas de página

#### Scenario: ID ausente o entorno no productivo
- **WHEN** el ID de medición no está configurado o el sitio se genera para desarrollo o vista previa
- **THEN** el HTML no incluye la etiqueta de GA4 ni inicia solicitudes a los servicios de Google Analytics

### Requirement: Minimización de datos enviados a GA4
La integración SHALL NOT enviar nombres, correos, teléfonos de visitantes, consultas jurídicas, contenido ingresado por personas ni otros datos personales identificables como parámetros de eventos. Los parámetros `page_location` SHALL omitir query y fragment de URL, `page_referrer` SHALL contener solo el origen, y Google Signals y la personalización de anuncios SHALL estar desactivados. La activación de producción SHALL esperar la revisión del estudio sobre el aviso de privacidad y el tratamiento de consentimiento que corresponda.

#### Scenario: Inspección de eventos y configuración de producción
- **WHEN** se revisa el HTML generado y el plan de medición antes de activar GA4
- **THEN** solo se envían vistas de página con URL y referente saneados, sin datos personales identificables, y consta la revisión del aviso de privacidad y del consentimiento aplicable
