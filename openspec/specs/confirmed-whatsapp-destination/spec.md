# confirmed-whatsapp-destination Specification

## Purpose

Define el destino internacional confirmado que utilizan las acciones de WhatsApp del sitio para que las consultas lleguen al canal vigente del estudio.

## Requirements

### Requirement: Las acciones de WhatsApp usan el número confirmado vigente
Las acciones de WhatsApp publicadas por el sitio SHALL abrir conversaciones con el número internacional confirmado `5491144482735` e incluir el mensaje inicial configurado. Este destino identifica WhatsApp; no habilita por sí solo llamadas telefónicas.

#### Scenario: Apertura de WhatsApp desde las páginas del sitio
- **WHEN** una persona activa un botón de WhatsApp en la portada, contacto o una página de servicio
- **THEN** el enlace `wa.me` dirige a `5491144482735`, conserva el mensaje inicial correspondiente y se presenta como acción de WhatsApp
