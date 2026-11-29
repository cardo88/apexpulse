# Runbook

Qué hacer ante cada falla conocida: síntoma, causa y corrección. Se completa en H5 con nodo caído, degradación de la web y pedidos de baja de contenido.

## Fuentes de datos

Errores de `make fetch` (adaptador OpenF1). El procedimiento completo ante un cambio de esquema está en el skill `fuente-de-datos`.

| Síntoma | Causa | Corrección |
|---------|-------|------------|
| `AVISO: stints: campos desconocidos: tyre_temperature=98.5` | OpenF1 agregó un campo; la descarga se completa igual | Sumarlo a `known` en `SCHEMAS` de `sources/openf1.py` y a la tabla de [fuentes-de-datos.md](fuentes-de-datos.md#validación-del-esquema) |
| `ERROR: OpenF1 intervals: el registro 0 no tiene gap_to_leader` | Campo obligatorio renombrado o eliminado | Guardar la muestra como fixture, ajustar `SCHEMAS` y el parser; registrar el incidente en esta tabla |
| `ERROR: OpenF1 laps: HTTP 429 tras 6 intentos` | Límite de tasa superado, por ejemplo por otra ejecución que no comparte `data/state/` | Esperar un minuto y reintentar; verificar que todas las ejecuciones usen el mismo `DATA_DIR` |
| `ERROR: OpenF1 laps: HTTP 503 tras 6 intentos` o `error de red` | OpenF1 caído o sin conexión | Reintentar más tarde; lo ya descargado de otras sesiones sigue en caché |
| `ERROR: 2026-las-vegas-r: ... queda disponible desde 2026-11-22T06:30:00+00:00` | La sesión no terminó o terminó hace menos de 30 minutos | Reintentar después de la hora indicada |
| `ERROR: 2026-bahrein-r: la sesión figura como cancelada en OpenF1` | La sesión no se corrió | Ninguna |
| `ERROR: ... no tiene una sesión Race en 'X' para 2026. Circuitos de OpenF1 en 2026: ...` | `circuit_short_name` distinto en ese año, o sesión que no existe (por ejemplo, sprint en un fin de semana sin sprint) | Corregir `openf1` en `services/core/src/apexpulse/config/circuits.toml` con un valor de la lista |
| 403 al descargar desde CI o la nube | Bloqueo de IPs de cloud | Descargar solo desde IP residencial; CI usa fixtures |
| `ERROR: 2026-monaco-r: no hay crudo completo de OpenF1 en ... Correr primero: make fetch SESSION=2026-monaco-r` | `make normalize` sin descarga previa, o descarga interrumpida (sin `manifest.json`) | Correr `make fetch SESSION=<id>` y repetir |
| `ERROR: OpenF1 2026-monaco-r: un registro no cumple el modelo v1: ...` | Un valor fuera de rango o de otro tipo (por ejemplo, un tiempo negativo) que el esquema de descarga no detecta | Guardar el registro como fixture, decidir si se corrige en el normalizador o si cambia el modelo (ver el versionado en [modelo-de-eventos.md](modelo-de-eventos.md#versionado)) |
| `AVISO: drivers: el crudo no tiene drivers, sin pilotos: 1 (por ejemplo correr make fetch SESSION=2026-monaco-r)` | Crudo bajado antes de sumar el endpoint `drivers`; el Parquet sale sin eventos `driver` | Correr `make fetch SESSION=<id>` (baja solo `drivers`, un request) y `make normalize SESSION=<id>` |
| `AVISO: drivers: name_acronym ausente o no es de 3 letras, omitidos: ...` | OpenF1 publicó un piloto sin código o con otro formato | Revisar el registro en `data/raw/<año>/<sesion>/openf1/drivers.jsonl.zst`; si el formato cambió, seguir "Cambio de esquema" del skill `fuente-de-datos` |
| `AVISO: laps: vueltas sin tiempo ni vuelta siguiente, omitidas: 7 (por ejemplo piloto 16 vuelta 65)` | Abandonos o la vuelta de la bandera roja: OpenF1 no tiene el tiempo y no hay vuelta siguiente | Ninguna; es esperable en carreras con abandonos |

## Replay

Errores de `make replay`. Diseño en [arquitectura.md](arquitectura.md#reloj-de-replay).

| Síntoma | Causa | Corrección |
|---------|-------|------------|
| `ERROR: no existe .../data/canonical/2026-monaco-r.parquet: correr make normalize SESSION=2026-monaco-r` | La sesión no se normalizó | `make normalize SESSION=<id>` (y antes `make fetch` si no hay crudo) |
| `ERROR: eventos fuera de orden en la fila 10 (...); volver a correr make normalize` | El Parquet no salió de `write_events` o lo editó otra herramienta | `make normalize SESSION=<id>` |
| `ERROR: 2026-monaco-r: esquema canónico 2.0, el replay espera 1.x; volver a correr make normalize SESSION=2026-monaco-r` | Parquet de otra versión mayor del modelo | `make normalize SESSION=<id>` con la versión actual |
| `ERROR: 2026-monaco-r: no hay datos para empezar la vuelta 30` | `FROM_LAP` fuera de las vueltas de la sesión, o anterior a las del crudo | Elegir una vuelta que tenga datos |
| El marcador dice `lidera ---` | La sesión no trae eventos de posición 1 hasta ese instante: OpenF1 publica la posición solo cuando cambia, y un recorte hecho a mano pierde el registro anterior a la ventana | Recortar con `make fixture`, que arrastra el último registro anterior de cada piloto; con la sesión completa no ocurre |

## Lecturas

Diagnóstico del motor de lecturas. Diseño en [lecturas.md](lecturas.md).

| Síntoma | Causa | Corrección |
|---------|-------|------------|
| `ConfigError: readings.toml [undercut_window]: claves desconocidas ... o faltantes ...` | Se editó `config/readings.toml` con una clave que el cargador no conoce, o falta una | Ajustar el archivo o `readings/config.py` (`load_config`) y actualizar `docs/lecturas.md` |
| `ConfigError: mensajes_es.toml: faltan estados ... o compuestos ...` | Se sumó un estado de pista o un compuesto al modelo sin su texto | Agregarlo a `[estados]` o `[compuestos]` de `config/mensajes_es.toml` |
| Falta la lectura de una parada bajo SC o VSC | La pasada no tiene `stop_duration` y la confirmación diferida venció: no llegó un stint con juego distinto en la vuelta de la pasada ni en la siguiente (por ejemplo, el stint se partió con el mismo juego) | Revisar `pit` y `stints` del piloto en el crudo; si OpenF1 cambió cómo marca los stints, seguir "Cambio de esquema" del skill `fuente-de-datos` y revisar `juego_distinto` |
| Ninguna lectura en una carrera con VSC | El estado `VSC` no se derivó: el texto de dirección de carrera cambió (hoy `VSC DEPLOYED` y `VSC ENDING`) | Verificar `make normalize SESSION=<id>`: debe listar `VSC` en "Estado de pista"; ajustar `sources/trackstatus.py` |
| Muchas lecturas de `undercut_window` hacia las vueltas 12 a 15 | Primera tanda: pelotón agrupado, mismo juego, umbrales sin calibrar. Antes de la vuelta 12 la regla no emite | Esperado hasta la calibración de H2; `min_lap` en `readings.toml` retrasa las lecturas del comienzo (ver "Lecturas en las primeras vueltas" en `lecturas.md`) |
| `make test` falla en `test_golden.py` con "la salida cambió" | Cambió un texto, un umbral, el normalizador o un fixture, y la salida de `cheap_stop` ya no coincide con `tests/golden/` | Leer el diff; si es intencional, `make golden-update`, revisar el diff completo y justificar el cambio en el commit |
| `cheap_stop:<piloto>:46` con `vuelta_propia` 46 en una carrera de 58 vueltas | OpenF1 publica un `lap_number` de `pit` incoherente (Australia) | Dato de la fuente, no del motor; ver `fuentes-de-datos.md`. Corrección prevista en H2 |

## Seguridad de la cadena de entrega

Alertas de los controles de [seguridad.md](seguridad.md) (ADR 0011).

| Alerta | Causa | Corrección |
|--------|-------|------------|
| `gitleaks` falla en CI o en el hook pre-commit | Un secreto real quedó en el commit o en lo que está en stage | Rotar el secreto de inmediato (ya puede estar expuesto si llegó a un push); limpiar el commit antes de empujarlo. Si es un falso positivo, agregar una excepción acotada por ruta en `.gitleaks.toml`, justificada |
| PR de Dependabot con un cambio de versión mayor | `semver-major-days` (14 en uv) venció sin que otro PR lo adelantara | Revisar el changelog de la dependencia antes de aprobar; si rompe algo, no mergear y abrir un issue |
| PR de Dependabot que no pasa `make check` | La nueva versión cambia una API que usa el código | No mergear; fijar la versión anterior en `pyproject.toml` hasta corregir el uso, o esperar un parche |
| CodeQL marca un hallazgo en code scanning | Un patrón inseguro detectado por el análisis estático | Revisar la alerta en la pestaña Security de GitHub; corregir o descartar con motivo si es un falso positivo |
| Scorecard baja de puntaje | Cambió algo que audita Scorecard (por ejemplo, se sacó el pinning por SHA de una acción) | Revisar el detalle en el badge o en scorecard.dev; las limitaciones ya aceptadas están en `seguridad.md` |
