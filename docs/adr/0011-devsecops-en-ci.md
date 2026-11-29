# 0011. La cadena de entrega se endurece con controles en CI, no con proceso humano

- Estado: Aceptado
- Fecha: 2026-11-29

## Contexto

El repositorio es público desde el primer commit (ADR 0008) y tiene un único mantenedor. El
ruleset `main-branch-protection` (id 27271606) exige pull request, `require_code_owner_review`
y no tiene actores con bypass: cualquier control que dependa de una segunda persona (revisión
humana obligatoria, CODEOWNERS) bloquea el propio merge del autor. Dependabot todavía no está
configurado, no hay análisis estático de código ni de los workflows, y los secretos no tienen
un escaneo dedicado ni local ni en CI.

## Decisión

Los controles de seguridad de ApexPulse son automáticos y corren en CI o en el hook local de
Git, sin exigir una segunda persona: Dependabot (dependencias de `services/core` y de
`.github/workflows/`), CodeQL (análisis estático de Python, advanced setup), OpenSSF Scorecard
(postura del repositorio, informativo), `actionlint` y `zizmor` (linters de los propios
workflows) y `gitleaks` (secretos, local y en CI). Reglas "S" (`flake8-bandit`) de ruff en
`services/core` detectan patrones inseguros en el código Python. El detalle de cada control está
en [docs/seguridad.md](../seguridad.md).

## Alternativas descartadas

- Fuzzing de las reglas del motor de lecturas: el motor es determinístico sobre eventos tipados
  por Pydantic; el fuzzing de esquema no agrega señal sobre lo que ya cubre mypy estricto.
- OpenSSF CII Best Practices Badge: pide un proceso de release y de reporte de vulnerabilidades
  más formal que el que tiene un proyecto de un solo autor; Scorecard ya cubre buena parte de la
  misma señal sin ese trámite.
- SLSA y firma de artefactos (sigstore/cosign): no hay releases de binarios ni imágenes que
  firmar; el proyecto se consume clonando el repo o corriendo desde fuente.
- Exigir commits firmados: GPG o SSH signing agrega fricción de setup sin mitigar un riesgo real
  con un solo autor y un solo dispositivo habitual.
- Trivy, hadolint y Checkov: no hay Dockerfile ni Terraform todavía (compose llega en H3, infra
  en H6); se reevalúa cuando existan.
- SBOM (CycloneDX o SPDX): sin releases de artefactos distribuibles, un SBOM no tiene consumidor;
  se reevalúa junto con SLSA si el proyecto empieza a publicar binarios.
- Sandbox de Claude Code como control de seguridad del repositorio: es un control del entorno de
  desarrollo, no de la cadena de entrega; ya está fuera de este ADR.
- Revisión humana obligatoria en el ruleset: un solo mantenedor no puede aprobar su propio PR, y
  el ruleset no tiene bypass; `required_approving_review_count` queda en 0.
- CODEOWNERS: con `require_code_owner_review: true` y sin bypass, agregar un archivo
  `CODEOWNERS` que nombre al propio autor traba todos los merges, por el mismo motivo que la
  revisión obligatoria. Ver [docs/seguridad.md](../seguridad.md).
- CodeQL default setup: el advanced setup (workflow propio) permite fijar las acciones por SHA
  y controlar el trigger exacto; el default setup no se versiona en el repo ni se audita con
  `actionlint`/`zizmor`.

## Consecuencias

- Cada PR corre más jobs (`actionlint`, `zizmor`, `gitleaks`, CodeQL); el tiempo de CI aumenta
  pero ningún control nuevo exige intervención humana adicional para mergear.
- Scorecard queda con limitaciones aceptadas y documentadas: Branch-Protection parcial (sin PAT
  de administrador no ve el ruleset completo), Code-Review bajo (un solo mantenedor) y los
  `uvx` de CI sin verificación de hash (ver docs/seguridad.md).
- Si el proyecto suma colaboradores, hay que revisar `required_approving_review_count` y
  CODEOWNERS de nuevo: lo descartado acá depende de que haya un solo mantenedor.
