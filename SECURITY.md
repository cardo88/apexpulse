# Política de seguridad

## Alcance

Este repositorio (código de `services/core` y de `web/`, workflows de CI y
documentación) y los datos derivados que publica (lecturas, análisis
post-carrera). No cubre las fuentes de datos externas (OpenF1, el archivo
estático de F1 Live Timing, Jolpica-F1): una vulnerabilidad ahí se reporta a
esos proyectos, no acá.

## Cómo reportar una vulnerabilidad

Usar [private vulnerability reporting de
GitHub](https://github.com/cardo88/apexpulse/security/advisories/new), en la
pestaña Security del repositorio. No abrir un issue público para una
vulnerabilidad sin confirmar.

El proyecto tiene un solo mantenedor y es personal, sin SLA contractual.
Como guía: confirmación de recepción dentro de 7 días, y una resolución o un
plan en un plazo razonable según la severidad, informado en el propio
advisory.

## Qué reportar acá

Vulnerabilidades de seguridad: ejecución de código, fuga de datos, bypass de
los controles de CI, secretos expuestos, dependencias con CVE explotable en
este proyecto. Para un error funcional (una lectura incorrecta, un dato mal
interpretado), abrir un issue normal.

## Baja de contenido

Para pedir la baja de un análisis o una lectura publicada (no es un reporte
de seguridad), seguir el proceso de [DISCLAIMER.md](DISCLAIMER.md).

## Controles vigentes

Detalle de los controles de la cadena de entrega (Dependabot, CodeQL,
Scorecard, escaneo de workflows y de secretos) en
[docs/seguridad.md](docs/seguridad.md).
