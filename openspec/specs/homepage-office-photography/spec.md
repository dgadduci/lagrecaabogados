# homepage-office-photography Specification

## Purpose

Esta capacidad presenta una fotografía real del frente del estudio en la portada para complementar la información sobre su trayectoria con una referencia visual del espacio institucional.

## Requirements

### Requirement: Fotografía institucional en el hero de inicio
La portada SHALL mostrar una fotografía del frente del estudio en el área visual junto al texto de trayectoria, en lugar del logo grande del hero.

#### Scenario: Visita a la portada
- **WHEN** una persona visita la página de inicio
- **THEN** ve la fotografía del frente junto al mensaje «Más de 55 años de trayectoria» y el logo institucional pequeño del encabezado sigue disponible

### Requirement: Integración visual y accesible de la fotografía
La fotografía SHALL conservar una representación reconocible del frente, integrarse con discreción al diseño, describirse con texto alternativo y adaptarse a pantallas angostas sin desbordamiento horizontal.

#### Scenario: Vista adaptable y accesible
- **WHEN** la portada se consulta en una pantalla angosta o con tecnología de asistencia
- **THEN** la fotografía conserva sus proporciones, no genera desplazamiento horizontal y su alternativa textual identifica el frente del estudio

### Requirement: Procedencia local de la fotografía
La fotografía SHALL servirse desde un recurso incluido en el proyecto y SHALL NOT depender de un host externo. El texto visible en la foto no SHALL cambiar los datos de contacto configurados en el sitio.

#### Scenario: Compilación estática
- **WHEN** se genera la salida estática del sitio
- **THEN** la fotografía está disponible localmente y ningún teléfono legible incidentalmente en la imagen se incorpora como enlace o dato de contacto
