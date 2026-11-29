# Seguridad

Controles de la cadena de entrega de ApexPulse (ADR 0011). El repositorio es
público, tiene un solo mantenedor y el ruleset `main-branch-protection`
(id 27271606) no tiene bypass: todo control que exija una segunda persona
bloquea el propio merge del autor. Por eso los controles de este documento
son automáticos (CI o hook local), no de proceso humano.

## Controles en CI

Workflows en `.github/workflows/`. Ninguno descarga datos de ninguna fuente
de F1 (regla no negociable de AGENTS.md); todos fijan sus acciones por SHA
de commit, con el tag como comentario.

| Workflow | Job | Qué hace | Bloquea el merge |
|----------|-----|----------|-------------------|
| ci.yml | `ruff, mypy y pytest` | Lint, tipos y tests de `services/core` | Sí |
| ci.yml | `check-docs, check-skills y check-private` | Documentación, skills y capa privada al día | Sí |
| ci.yml | `actionlint` | Linter de sintaxis y semántica de los workflows | Sí |
| ci.yml | `zizmor` | Linter de seguridad de los workflows (permisos, inyección, pinning); auditorías online con `GITHUB_TOKEN` | Sí |
| ci.yml | `gitleaks` | Secretos en el historial de la rama (binario standalone, no gitleaks-action) | Sí |
| ci.yml | `pip-audit` | CVE conocidas en las dependencias de `services/core` (incluye el grupo dev) | No (`continue-on-error: true`); informativo |
| codeql.yml | `CodeQL` | Análisis estático de Python (advanced setup); pull_request, push a main y cron semanal | Sí, vía code scanting (no agregado al ruleset en este cambio) |
| scorecard.yml | `Scorecard` | Postura OpenSSF del repositorio; push a main, cron semanal y `workflow_dispatch` (trigger experimental según la doc del action) | No; informativo, con badge en README.md |

`actionlint`, `zizmor` y `gitleaks` también corren localmente con
`make check-workflows` y `make check-secrets` (requieren red e instalar las
herramientas; detalle en [setup-local.md](setup-local.md)).

## Controles locales

- `make check-secrets` (hook pre-commit, junto a `check-private`): gitleaks
  sobre lo que queda en stage. Si el binario no está instalado, avisa por
  stderr y sale en 0 (no bloquea a quien no lo tiene instalado); si está,
  corre `gitleaks git --pre-commit --redact --staged` y falla ante
  hallazgos. Entra en `make check`.
- `.gitleaks.toml`: una excepción, acotada a `docs/fuentes-de-datos.md` y a
  la coincidencia con `meeting_key` (un nombre de columna de OpenF1 en una
  tabla de referencia, no un secreto). No exime el archivo entero.
- Reglas `S` (flake8-bandit) de ruff sobre `services/core`. `S101` (assert)
  está ignorado en `tests/*` (ahí es la forma normal de verificar) y, para
  no dejar `make lint` en rojo, también en tres invariantes de datos ya
  validados más arriba: `apexpulse/calibracion.py`,
  `apexpulse/readings/cheap_stop.py` y `apexpulse/readings/undercut.py`. El
  tratamiento de esos tres (cambiarlos a una excepción explícita, dejarlos
  como están, u otra forma) queda pendiente de una decisión del autor.

## Dependabot

`.github/dependabot.yml`: ecosistema `uv` sobre `services/core` (el lock es
`uv.lock`) y `github-actions` sobre la raíz, semanal. Cooldown: 5 días por
defecto en `uv` (14 major, 7 minor, 3 patch) y 3 días por defecto en
`github-actions`, que no admite cooldown por tipo de SemVer. Minor y patch
de `uv` se agrupan; los major quedan sin agrupar, para no demorar un parche
de seguridad detrás de un cambio grande.

zizmor marca estos valores como `dependabot-cooldown` (pide 7 días de piso);
la excepción, justificada, está en `.github/zizmor.yml`: es una decisión
explícita de no demorar parches en un repo de un solo mantenedor, no un
olvido.

## Política de vulnerabilidades

[SECURITY.md](../SECURITY.md): reporte por private vulnerability reporting
de GitHub, sin SLA contractual (guía: confirmación en 7 días). Alcance: este
repositorio y los datos derivados que publica; no cubre las fuentes
externas. La baja de contenido publicado (no es un reporte de seguridad)
sigue el proceso de DISCLAIMER.md, separado de este documento.

## `.claude/settings.json`

`permissions.deny` agrega, sobre lo que ya hace ADR 0008:

- `Read`/`Edit` sobre `.private/infra-nodo/**`: los datos del nodo propio
  (hostnames, IP, configuración del túnel) no se leen ni se editan desde
  esta sesión de Claude Code. No se deniega `.private/` completo porque
  AGENTS.md exige leer y, al cerrar una sesión, editar `.private/estado.md`.
  Probado: un `Read` sobre un archivo de `infra-nodo/` se rechaza con "File
  is in a directory that is denied by your permission settings."
- `Read`/`Edit` sobre `.env` y `.env.*`: variables de entorno locales, nunca
  secretos versionados (regla no negociable de AGENTS.md), pero tampoco
  hace falta que el agente las lea.
- `Bash` sobre `git push` con `--force` o `-f`, en varias posiciones del
  comando. Es un refuerzo de esta sesión, no un control de plataforma: ver
  la limitación en "Alcance y límites".

## Alcance y límites

- **Guardrail de `.private/`**: ninguno de estos controles lee ni escanea
  `.private/` más allá de lo que ya hace `make check-private` (ADR 0008):
  esa carpeta es un repo git independiente, ignorado por el público. Las
  herramientas que respetan `.gitignore` la saltean igual que antes.
- **Habilitar `infra-nodo` en H7**: `.claude/settings.json` deniega
  `Read`/`Edit` sobre `.private/infra-nodo/**`. Si en H7 hace falta que
  Claude Code la edite (por ejemplo para documentar el túnel), esa
  restricción se cambia editando el `settings.json` versionado del repo
  público; no hay una forma de habilitarla sin ese commit.
- **Fuerza del `deny` local contra force-push**: con el ruleset actual, el
  control real contra reescribir `main` es la regla `non_fast_forward` (sin
  bypass). El `deny` de `git push --force`/`-f` en `.claude/settings.json`
  es un refuerzo local para esta sesión de Claude Code, no una barrera de
  plataforma: no cubre un push con `+refspec` (que también fuerza) ni
  `git push --delete`, y no aplica a otra herramienta de git fuera de
  Claude Code.
- **CODEOWNERS**: no se agrega. El ruleset tiene
  `require_code_owner_review: true` sin actor de bypass; un `CODEOWNERS`
  que nombre al único mantenedor le impediría aprobar su propio PR y
  trabaría todos los merges. Mismo motivo por el que
  `required_approving_review_count` queda en 0: revisión humana obligatoria
  no es viable con un solo mantenedor y este ruleset.
- **Checks requeridos del ruleset usan el nombre del check-run** (el `name:`
  del job), no el id del workflow ni del job. Un nombre incorrecto traba
  todos los merges porque el ruleset no tiene bypass; los nombres reales se
  toman de `gh api repos/cardo88/apexpulse/commits/<sha>/check-runs` sobre
  el propio PR que agrega estos workflows, no de memoria.
- **Limitaciones aceptadas de Scorecard**: `Branch-Protection` queda parcial
  porque Scorecard necesita un PAT con permiso de administrador para ver el
  ruleset completo por la API clásica de protección de rama, y esta tarea
  no crea un PAT nuevo. `Code-Review` queda bajo porque hay un solo
  mantenedor (nadie puede revisar el propio PR). Los `uvx` de CI
  (`zizmor`, `pip-audit`) instalan paquetes de PyPI sin verificación de
  hash: `uvx` resuelve por versión fija, no por hash pineado.
- **Aprobación de workflows de colaboradores nuevos**: GitHub exige por
  defecto aprobación para ejecutar workflows de quienes contribuyen por
  primera vez (`first_time_contributors`). Esa política se configura por
  API solo a nivel de organización o enterprise
  (`/orgs/{org}/actions/permissions/fork-pr-contributor-approval`);
  `cardo88/apexpulse` es un repositorio personal, sin organización, así que
  queda en el valor por defecto de GitHub sin un endpoint propio para
  cambiarlo.
- **CodeQL no está en los checks requeridos del ruleset** en este cambio:
  corre en cada PR y publica en code scanning, pero agregarlo como check
  requerido queda para cuando haya evidencia de cuánto tarda (puede ser
  más lento que los demás jobs y bloquear merges por timeout).

## Ajustes de plataforma

Verificados con un GET real contra la API; "pendiente" es lo que esta tarea
no tocó, con el motivo.

| Ajuste | Estado | Verificado | Aplicar (`gh api`) | Verificar (`gh api`) |
|--------|--------|------------|---------------------|------------------------|
| Dependabot alerts | Aplicado | 2026-11-29 | `-X PUT repos/cardo88/apexpulse/vulnerability-alerts` | `repos/cardo88/apexpulse/vulnerability-alerts` (204) |
| Dependabot security updates automáticos | Aplicado | 2026-11-29 | `-X PUT repos/cardo88/apexpulse/automated-security-fixes` | `repos/cardo88/apexpulse/automated-security-fixes` (`enabled: true`) |
| Private vulnerability reporting | Aplicado | 2026-11-29 | `-X PUT repos/cardo88/apexpulse/private-vulnerability-reporting` | `repos/cardo88/apexpulse/private-vulnerability-reporting` (`{"enabled":true}`) |
| Secret scanning | Ya estaba activo | 2026-11-29 | (ninguno; viene activo en repos públicos) | `repos/cardo88/apexpulse --jq .security_and_analysis.secret_scanning.status` (`enabled`) |
| Secret scanning push protection | Ya estaba activo | 2026-11-29 | (ninguno) | `repos/cardo88/apexpulse --jq .security_and_analysis.secret_scanning_push_protection.status` (`enabled`) |
| Permisos por defecto del `GITHUB_TOKEN` | Ya estaba en solo lectura | 2026-11-29 | (ninguno) | `repos/cardo88/apexpulse/actions/permissions/workflow` (`default_workflow_permissions: read`) |
| Aprobación de PR por Actions | Ya estaba deshabilitada | 2026-11-29 | (ninguno) | `repos/cardo88/apexpulse/actions/permissions/workflow` (`can_approve_pull_request_reviews: false`) |
| Aprobación de workflows de colaboradores nuevos | Pendiente | — | Sin endpoint a nivel de repo personal (ver "Alcance y límites") | — |
| `apexpulse-private` sigue privado | Verificado, sin cambio | 2026-11-29 | (ninguno) | `gh repo view cardo88/apexpulse-private --json visibility` (`PRIVATE`) |
| Ruleset `main-branch-protection` con los checks nuevos | Pendiente | — | `-X PUT repos/cardo88/apexpulse/rulesets/27271606` con el cuerpo completo (reemplaza todo) | `repos/cardo88/apexpulse/rulesets/27271606` |

El PUT del ruleset se aplica después de ver correr los jobs nuevos en el PR
de este cambio (para tomar los nombres reales de los check-runs) y antes de
mergearlo; el GET previo queda guardado fuera del repo como respaldo.
