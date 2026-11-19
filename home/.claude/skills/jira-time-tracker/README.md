# jira-time-tracker

Skill de Claude Code (también funciona en T3 Code) para cargar las horas del día en Jira. Reconstruye la actividad
a partir de git, GitHub, transcripts de Claude Code, threads de T3 Code (también de máquinas remotas por SSH, ver `sources.remote`), Chrome, ERPNext, Outlook/Teams y
documentos, propone bloques de tiempo y los carga **solo** después de que los confirmes.

- Los scripts (Python, solo stdlib) recolectan, normalizan, validan, calculan las variantes
  (agrupar / descontar almuerzo) y arman la página de revisión.
- El agente interpreta qué actividad corresponde a qué incidencia y redacta los comentarios.
- Para las incidencias con horas, el script sugiere un cambio de estado según el estado actual
  de Jira, GitHub y git: resolver si hay un PR mergeado y ese es el último día con actividad,
  pasar a revisión si hay un PR abierto, o a en curso si no se empezó. La página lo muestra como
  sugerencia; no se aplica sin que lo elijas.
- La revisión se hace en una página interactiva que sirve un servidor local (`scripts/server.py`,
  solo en `127.0.0.1` y con token). En T3 Code el agente la abre en el navegador integrado; en
  Claude Code te da el link. La página guarda cada cambio en el servidor, el agente se entera de
  los envíos siguiendo su log de eventos y la página se recarga sola cuando el agente arma una
  versión nueva. Al terminar, el agente apaga el servidor.
- En la página, los comentarios de los worklogs y el resumen y los campos de las incidencias
  nuevas se editan directamente. Los niveles (breve, normal, detallado) son textos sugeridos:
  elegís uno y lo retocás si querés.
- Dentro de T3 Code la página usa los colores de tu tema: el agente dibuja un fragmento en el
  chat (`server.py theme-snippet`) que le manda al servidor los colores reales, y quedan
  guardados para las próximas corridas. Hasta entonces usa el tema base de T3; fuera de T3, la
  paleta IEA (solo claro). La página es sobria a propósito: neutros más el color principal del
  tema. Solo los gráficos (la franja del día y los totales) usan un color por incidencia;
  en T3 salen del color principal, el de advertencia y el de error del tema, con variantes.
  Fuera del gráfico, solo los avisos, la confianza baja y lo que se va a absorber llevan otro
  color.
- Se puede correr varias veces en el mismo día, por ejemplo antes del almuerzo y a la salida.
  Cada corrida es una tanda: al cerrarla, el agente la archiva en `state/<fecha>/runs/<n>/`, y
  la siguiente arranca en el corte de la última que se cargó. El almuerzo se descuenta en una
  sola tanda.
- La carga en Jira la hace `plan.py load` por la API (con `JIRA_API_TOKEN`), recién cuando
  apretás "Cargar en Jira": crea las incidencias nuevas, carga los worklogs, aplica
  transiciones y comentarios, y verifica. Cada paso queda en `state/<fecha>/load_log.json`; si
  algo falla, se retoma desde ese paso.
- Las fuentes MCP (Teams, mails, calendario, SharePoint, Drive) las consulta un subagente por
  fuente, en paralelo; cada uno escribe `state/<fecha>/raw/mcp_<fuente>.json`.
- El uso de esa página cuenta como actividad del día en que se hace (fuente `jtt`): la página le
  avisa al servidor como máximo una vez por minuto, solo si la estás usando (mouse, teclado,
  scroll) con la pestaña visible. Si te vas o la dejás de fondo no hay avisos, y después de
  `sources.review_page.idle_gap_minutes` (5 por defecto) sin uso el tramo se corta.

## Instalación

Ubicar el skill dentro de un `.claude` (por ejemplo `~/.claude/skills/jira-time-tracker`,
`~/cowork/.claude/skills/jira-time-tracker` o un skill sincronizado en
`~/.claude/skills/synced/<bucket>/jira-time-tracker`). Config, credenciales y estado se guardan en el `.claude` más cercano que lo contiene, en `<.claude>/jira-time-tracker/`:

```sh
mkdir -p ~/.claude/jira-time-tracker   # para ~/.claude/skills/jira-time-tracker
```

Si el skill no está dentro de ningún `.claude`, se usa `~/.config/jira-time-tracker/`.

Requisitos: Python ≥ 3.11, `git`, `gh` (autenticado), `sqlite3`.

La primera vez que se invoca el skill sin `config.json`, entra en **modo setup**: verifica
las dependencias y arma `<.claude>/jira-time-tracker/config.json` con vos (ver
`config.example.json`).

### Credenciales

Las credenciales se cargan **a mano** en `<.claude>/jira-time-tracker/.env`:

```sh
JIRA_API_TOKEN=...        # https://id.atlassian.com/manage-profile/security/api-tokens
ERPNEXT_API_KEY=...       # ERPNext → Mi configuración → Acceso API → Generar claves
ERPNEXT_API_SECRET=...
```

```sh
chmod 600 <.claude>/jira-time-tracker/.env
```

## Archivos

| Ruta | Contenido |
|---|---|
| `<.claude>/jira-time-tracker/config.json` | proyectos, estados excluidos, fuentes, reglas, modos de revisión |
| `<.claude>/jira-time-tracker/.env` | credenciales |
| `<.claude>/jira-time-tracker/state/<fecha>/` | datos crudos, digest, plan, estado de Jira y página de revisión del día |
| `<.claude>/jira-time-tracker/state/<fecha>/status_signals.json` | PRs vinculados y último commit de cada incidencia, para sugerir el estado |
| `<.claude>/jira-time-tracker/state/<fecha>/page_state.json` | lo que el usuario marcó en la página |
| `<.claude>/jira-time-tracker/state/metrics.jsonl` | una línea por tanda cerrada con sus métricas (ver `scripts/metrics.py report`) |
| `<.claude>/jira-time-tracker/state/<fecha>/runs.json` y `runs/<n>/` | tandas cerradas del día (rango, resultado, almuerzo) y sus archivos |
| `<.claude>/jira-time-tracker/state/activity/<fecha>.jsonl` | uso de la página de revisión, por el día en que se usó |
| `<.claude>/jira-time-tracker/state/<fecha>/server.*` | puerto y token (`server.json`), log de eventos para el agente (`server.log`) y errores (`server.err`) |
| `assets/review.html` | plantilla de la página de revisión (el script le inyecta los datos) |

### Modos de revisión

`review` en `config.json` define cómo abre la página (después se cambia con los toggles):

```json
"review": { "group": true, "lunch": true, "lunch_minutes": 30,
            "lunch_window": ["12:30", "14:00"], "comment_level": "normal" }
```

- **Agrupar:** junta el tiempo de cada incidencia en la menor cantidad de worklogs, respetando
  el total y sin mover reuniones, worklogs existentes, huecos ni salidas. Con el almuerzo
  activado, agrupa la mañana y la tarde por separado: no pasa trabajo de un lado al otro.
- **Descontar almuerzo:** deja `lunch_minutes` sin trabajar dentro de `lunch_window`. Se
  descuentan de la incidencia que cubre el tramo de menor actividad; si ya hay un hueco que
  alcanza, se usa ese.

Las rutas se pueden cambiar con `JTL_CONFIG_DIR` y `JTL_STATE_DIR`.

## Tests

```sh
python -m unittest discover -s tests -t .
```
