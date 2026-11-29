# Changelog

Todos los cambios relevantes de este proyecto se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/).

## [Unreleased]

### Security
- Cadena de entrega endurecida en CI (ADR 0011): Dependabot (uv y github-actions, con cooldown
  y agrupamiento de minor+patch de uv), CodeQL (advanced setup sobre Python), OpenSSF Scorecard
  (informativo, con badge en README.md), `actionlint` y `zizmor` sobre los propios workflows, y
  `gitleaks` (binario standalone, local y en CI) para secretos. Detalle, qué bloquea el merge y
  las limitaciones aceptadas en docs/seguridad.md.
- `pip-audit` sobre las dependencias de `services/core` (informativo, con cron semanal).
- Reglas `S` (flake8-bandit) de ruff en `services/core`; tres `assert` sobre invariantes de
  `calibracion.py`, `readings/cheap_stop.py` y `readings/undercut.py` quedan con `S101`
  ignorado a la espera de una decisión del autor (ver docs/seguridad.md).
- `.claude/settings.json`: `permissions.deny` sobre `.private/infra-nodo/**`, `.env`/`.env.*` y
  `git push --force`/`-f` en esta sesión de Claude Code.
- SECURITY.md: reporte de vulnerabilidades por private vulnerability reporting de GitHub.
- Ajustes de plataforma aplicados y verificados: Dependabot alerts, actualizaciones de
  seguridad automáticas y private vulnerability reporting (detalle en docs/seguridad.md).

### Changed
- Roadmap: H1 figura como cerrado con la etiqueta v0.1.0 ya cortada.
- `cheap_stop`: `VSC_ENDING` ya no cuenta como neutralización (`SC_ENDING` sí sigue contando);
  el caso de borde de Australia v34 (BOR) pasa de lectura a negativo limpio (H2 t1).
- El normalizador de OpenF1 deriva `PitLane.lap` de `laps` por el instante de la pasada, en vez
  de usar el `lap_number` crudo de `pit` (incoherente en 10 de 26 pasadas de Australia; cambia
  el golden de `cheap_stop` de esa sesión) (H2 t1).
- `undercut_window`: la línea de base para elegir `max_gap_s` y `min_tyre_age_laps` pasa a ser
  el complemento de cada candidato (los intentos que no cumplen ese umbral en particular), no
  una tasa global fija; la regla de decisión en docs/lecturas.md queda documentada así, aclarando
  que se escribió después de la primera corrida de `make calibrar`, no antes (H2 t2).
- `max_gap_s` (2,0 s) queda con evidencia empírica a favor del valor actual; `min_tyre_age_laps`
  (10) no es testeable con el corpus disponible; no se agrega un filtro de diferencia de edad
  entre perseguidor y rival por falta de evidencia suficiente. Ningún valor cambió (H2 t2).
- Validación única sobre Austin y Singapur después de elegir los umbrales con la calibración
  (H2 t2).

### Added
- Tests de borde para la derivación de `PitLane.lap`: pasada en la vuelta 1 (límite conocido,
  deriva vuelta 0), bajo bandera roja y en el instante exacto de un inicio de vuelta (H2 t2).
- `make escanear YEAR=<año>`: escaneo liviano de las carreras de OpenF1 de un año (lluvia,
  paradas en verde, SC/VSC, bandera roja), para elegir sesiones sin bajarlas enteras (H2 t2).
- Test explícito de que `"CHEQUERED FLAG"` no se confunde con una bandera roja real (contiene
  la subcadena `"RED FLAG"`; encontrado al escribir el escaneo de arriba) (H2 t2).
- `make calibrar`: mide intentos reales de undercut (independientes de la lectura) sobre
  sesiones normalizadas, con tablas de tasa de éxito acumulada por gap y por edad, tramos de
  apoyo, diferencia de edad y sensibilidad de K; para elegir `max_gap_s` y `min_tyre_age_laps`
  de `undercut_window` con la regla de decisión de docs/lecturas.md (H2 t2).
- Fixtures de Barcelona y Hungría (`fixtures/sessions/2026-barcelona-r` y `2026-hungria-r`),
  vueltas 4 a 14: la primera tanda de paradas en verde de cada carrera, con y sin lectura de
  `undercut_window` (H2 t2).
- `undercut_window`: guarda `min_vueltas_restantes` (11, empírico: percentil 10 de vueltas
  restantes en paradas reales bajo verde de Barcelona, Austria, Hungría y São Paulo). No abre
  la ventana si al perseguidor le quedan menos, cuando el circuito tiene el total de vueltas
  validado en `circuits.toml`. `RaceState.total_laps`, completado por `Replay` desde
  `circuits.toml` (H2 t2).
- `Circuit.vueltas` (total de la carrera) en `circuits.toml`, validado contra el evento
  `FINISHED` de una carrera completa real, para los 8 circuitos con una sesión bajada (Mónaco,
  Australia, São Paulo, Barcelona, Austria, Hungría, Estados Unidos y Singapur) (H2 t2).
- Golden de `undercut_window` sobre las ventanas de Barcelona y Hungría; es regresión, no
  valida que las lecturas sean correctas (eso lo da la calibración) (H2 t2).
- Test de que las lecturas de un fixture coinciden con las de la carrera completa filtradas a
  esa ventana (Barcelona y Hungría; se saltea sin la carrera completa en `data/`) (H2 t2).

### Fixed
- `Replay.seek` hacia atrás perdía `RaceState.total_laps` al reiniciar el estado; lo conserva
  (H2 t2).

## [0.1.0] - 2026-11-15

### Added
- Estructura inicial del repositorio, licencia MIT y aviso de proyecto no oficial.
- Instrucciones para agentes (`AGENTS.md`, `CLAUDE.md`) y skills `cambio-documentado`, `nuevo-adr` y `sesion-replay`.
- Documentación base: índice, roadmap, arquitectura, fuentes de datos y contexto para agentes.
- ADR 0001 a 0008 con las decisiones iniciales.
- Capa privada en `.private/`, ignorada por este repositorio, y verificación `make check-private` que impide versionarla.
- Plantilla de pull request con el bloque "Docs".
- Paquete `apexpulse` mínimo en `services/core/` (uv, Python 3.13) con ruff, mypy estricto y pytest.
- CI en GitHub Actions: ruff, mypy, pytest, `check-docs`, `check-skills` y `check-private` en cada PR y en main.
- `make setup`, `make lint`, `make typecheck`, `make test`, `make check-docs`, `make check-skills`, `make mapa` y `make help`.
- `scripts/check_docs.py`: CHANGELOG, matriz de documentación, enlaces relativos, límites de líneas y mapa al día.
- `scripts/check_skills.py`: formato Agent Skills y correspondencia con la tabla de skills de `AGENTS.md`.
- `docs/ai/mapa-codigo.md`, generado por `make mapa`, y `docs/setup-local.md` con requisitos y verificaciones.
- Hook Stop de Claude Code que corre `make -s check-docs WARN=1` y hook pre-commit que corre `make check-private`.
- Adaptador OpenF1 (`sources/openf1.py`) con caché local en `data/raw`, límite de 3 req/s y 30 req/min compartido entre ejecuciones, reintentos con backoff ante 429, 5xx y errores de red, y validación de esquema por endpoint.
- `make fetch SESSION=<id>` (`python -m apexpulse fetch`), con `FORCE=1` para ignorar la caché.
- Identificador de sesión `<año>-<circuito>-<tipo>` y tabla de circuitos en `services/core/src/apexpulse/config/circuits.toml`.
- Crudo en JSONL zstd con manifiesto por sesión (`sources/rawstore.py`).
- Test de contrato de OpenF1 con respuestas grabadas de `2026-sao-paulo-r` y bloqueo de red en los tests.
- Skill `fuente-de-datos` y `docs/runbook.md` con los errores de descarga.
- Modelo canónico de eventos v1 (`apexpulse.model`, esquema 1.0): ocho eventos inmutables en Pydantic con instante UTC (lap, stint, pit, position, interval, race_control, track_status y weather), orden total y determinístico, y persistencia en un Parquet ancho por sesión.
- Normalizador de OpenF1 (`sources/openf1_normalize.py`) y `normalize` en el contrato `SourceAdapter`.
- Estado de pista derivado de los mensajes de dirección de carrera (`sources/trackstatus.py`): SC, VSC, sus finales, bandera roja con reanudación y fin de sesión.
- `make normalize SESSION=<id>` (`python -m apexpulse normalize`), que escribe `data/canonical/<sesion>.parquet`.
- Fixture `2026-monaco-r` con el tramo del SC con paradas en boxes y la bandera roja, y tests de contrato de `race_control` y de la normalización.
- `docs/modelo-de-eventos.md` y tabla de mapeo de OpenF1 a eventos canónicos en `docs/fuentes-de-datos.md`.
- Endpoint `drivers` de OpenF1 en el adaptador, con su esquema, caché y test de contrato, y fixtures `drivers.json` de `2026-monaco-r` y `2026-sao-paulo-r`.
- Evento canónico `driver` (`DriverInfo`): número del auto, código de 3 letras (`acronym`), nombre y equipo, con `t` igual al inicio de la sesión. Columnas `acronym`, `name` y `team` en el Parquet.
- Reloj de replay (`apexpulse.replay`): reloj inyectable (`SystemClock` y `FakeClock`), reproducción de `data/canonical/<sesion>.parquet` en el orden del normalizador, con multiplicador de velocidad, modo sin espera, pausa, `seek`, `seek_lap` y recorte opcional de huecos (`max_gap_s`).
- Estado acumulado de la carrera (`RaceState`) como fold puro de los eventos, con la convención de vuelta en curso del líder y el líder como piloto en posición 1.
- `make replay SESSION=<id> [SPEED=<n>] [NOWAIT=1] [FROM_LAP=<n>] [VERBOSE=1]` (`python -m apexpulse replay`), con salida por consola en hora UTC.
- `make fixture SESSION=<id> DESDE=<iso> HASTA=<iso> LAPS=<a>-<b>` (`sources/openf1_recorte.py`): recorta el crudo a una ventana sin modificar registros y arrastra, por piloto, el último registro anterior a la ventana y a la largada de `position` e `intervals`, el último stint previo y la última vuelta completada previa.
- Fixture `2026-sao-paulo-r` como ventana de las vueltas 12 a 20 (21 pasadas por boxes, 3 sin `stop_duration`); el mínimo de tres registros por endpoint queda en `fixtures/contract/2026-sao-paulo-r/` para el test de contrato.
- Tests de `test_trackstatus.py` con los textos reales de OpenF1 para el VSC.
- Motor de lecturas (`apexpulse.readings`): `Engine`, `Reading` con evidencia numérica y texto en español, configuración validada (`config/readings.toml`, umbrales sin calibrar) y plantillas (`config/mensajes_es.toml`). Es causal y su estado es un fold de los eventos: tras un seek produce las mismas lecturas que la reproducción continua, sin repetir las anteriores. `Replay` acepta un `Observer` y `Step` trae `readings`; `make replay` imprime las líneas `LECTURA`.
- Seguimiento de paradas reales (`readings/stops.py`): `stationary_s` no nulo, o stint nuevo en la vuelta de la pasada o la siguiente con juego de neumáticos distinto, con confirmación diferida que vence sin emitir.
- Regla `cheap_stop`: parada real bajo SC o VSC, con evidencia observable (sin afirmar ahorro de tiempo).
- Regla `undercut_window`: auto a 2 s o menos del de adelante con neumático viejo durante 2 vueltas, con guardas contra autos doblados, vueltas de boxes y paradas recientes.
- `docs/lecturas.md`: catálogo de reglas, definición de parada real, umbrales sin calibrar y la medición de las 15 parejas confundidas. La regla de undercut no conoce las vueltas restantes.
- Skill `nueva-lectura`.
- Fixture `2026-australia-r` (tres VSC, vueltas 12 a 35, 1,49 MiB) y fixture de carrera completa `fixtures/contract/2026-sao-paulo-r-paradas/` solo con `pit`, `stints`, `laps` y `race_control`.
- `make fixture` con `SALIDA=<dir>` y `VACIAR=<endpoints>`.
- Golden tests de `cheap_stop` sobre Mónaco, Australia y São Paulo (`services/core/tests/golden/`, `tests/test_golden.py`): Mónaco 8 lecturas, Australia con los VSC de las vueltas 12 (10) y 18 (4) y el de la 34 (1, de borde: pasada con el estado en `VSC_ENDING`), São Paulo 0.
- `make golden-update [SESSION=<id>]`: regraba los golden y muestra el diff; el test normal nunca escribe (`pytest --golden-update`).
- Propiedades de `undercut_window` (`tests/test_propiedades.py`): causalidad, una lectura por pareja y stint, estabilidad tras seek y respeto de la vuelta mínima, sobre los fixtures y, si están, sobre las carreras completas.
- Test de pipeline completo desde los fixtures (`tests/test_pipeline.py`): dos corridas independientes dan los mismos avisos, bytes de Parquet, lecturas, consola y salida de la CLI.
- Guarda `[undercut_window] min_lap` (por defecto 5, sin calibrar) y evidencia `vuelta_perseguidor`; `undercut_window` pasa a la versión 2. No cambia la salida de las tres carreras de prueba.
- Test que cubre el aviso del normalizador cuando omite un stint sin `tyre_age_at_start`.
- `docs/setup-local.md` completo (tests, golden, tiempos de un clon limpio) y `docs/lecturas.md` con los casos verificados, el análisis de las lecturas de las primeras vueltas y la sección de golden y propiedades.

### Changed
- Dependencias de `services/core`: se suman `pydantic` y `pyarrow`.
- Los fixtures recortados escriben un registro por línea en vez de un campo por línea: el mismo contenido pesa alrededor de un 15 % menos y el diff de git se lee por registro.
- `fixtures/sessions/2026-sao-paulo-r/` pasa de tres registros por endpoint a una ventana reproducible; los tests de contrato del adaptador usan `fixtures/contract/2026-sao-paulo-r/`.
- El replay pliega sin emitir los eventos anteriores a la largada que trae un fixture recortado (posiciones de la grilla).
- `FakeClock` de los tests pasa de `tests/conftest.py` a `apexpulse.replay.clock`; conftest lo reexporta y los tests del límite de tasa no cambian.
- Modelo canónico: esquema 1.1 (versión menor). Los archivos 1.0 se siguen leyendo; renormalizar para tener los eventos `driver`.
- `make fetch` con un manifiesto al que le faltan endpoints baja solo esos, en lugar de descargar toda la sesión otra vez.
- El normalizador de OpenF1 avisa y sigue si el crudo no tiene `drivers`.
- La tabla de comandos de `AGENTS.md` y el skill `sesion-replay` usan `make golden-update` en lugar del `make golden` previsto; el skill `nueva-lectura` describe el golden y las propiedades.

### Fixed
- La edad del neumático de las lecturas cuenta la vuelta que se acaba de completar (un stint que empieza en la vuelta 1 tiene 10 vueltas de uso al completar la 10).
- El estado de pista `VSC` nunca se derivaba: OpenF1 publica `VSC DEPLOYED` y `VSC ENDING` (14 de las 20 carreras 2026) y `sources/trackstatus.py` solo reconocía `VIRTUAL SAFETY CAR ...`. Ahora acepta ambos textos.
- Los fixtures recortados de `2026-monaco-r` no traían quién lidera ni la distancia de cada auto (OpenF1 publica `position` e `intervals` solo al cambiar): la consola decía `lidera ---`. El recorte ahora arrastra el último registro previo de cada piloto.
- `make check-private` ya no falla en un clon sin `.private/` (por ejemplo, en CI).
