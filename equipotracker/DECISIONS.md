# EquipoTracker -- Decisiones de diseno

Orden cronologico aproximado. Si una decision se revierte o cambia, edita
la entrada en vez de dejar las dos contradictorias.

## Auth: de "sin password" a correo + password

Version original: sin password, el equipo era chico y confiable, elegias tu
nombre de una lista. Se migro a correo + contrasena (PBKDF2-HMAC-SHA256,
libreria estandar -- no se pudo instalar `bcrypt` por el proxy de paquetes
de Walmart, y para este caso no hace falta: sin salt-rounds configurables
pero con salt aleatorio por usuario, suficiente para una app interna chica).

- `User` gano columnas `email` (unico) y `password_hash`, nullable para no
  romper usuarios ya existentes.
- Migracion automatica en `database.py`: si la base ya existia, le agrega
  las columnas nuevas sola al arrancar.
- Alta de cuenta nueva (`/login/new`) "reclama" un usuario existente por
  nombre si ya tenia tareas asignadas, en vez de duplicarlo.
- Se agrego un flag `is_admin` en `User` + `require_admin()` en `deps.py`,
  listo para proteger rutas especificas en el futuro (borrar proyectos,
  gestionar usuarios) -- hoy no se usa en ninguna ruta todavia.

## Buscador de CP: sin password aparte

La app original (`seller_cp_finder`) tenia su propio login usuario+password
con roles de admin, separado del de EquipoTracker. Se decidio NO traer eso:
quien ya entro a EquipoTracker puede usar todo el buscador de CP, incluido
lanzar sincronizaciones contra Seller Center. Un solo login que recordar.

## Drag-and-drop simple y robusto

En vez de calcular diffs de posicion, cada movimiento en el tablero
resincroniza el orden completo de las 4 columnas en una sola llamada
(`POST /projects/{id}/reorder`). Mas facil de razonar, mas dificil que se
desincronice.

## HTMX OOB swaps para el modal de tareas

Al editar o borrar una tarea, el modal se cierra y la tarjeta del tablero
se actualiza en la misma respuesta, sin JS custom mas alla de inicializar
SortableJS.

## Sincronizar corre en un hilo de Python, no en un job queue

Herramienta interna de un puñado de personas, no un sistema multiusuario de
verdad -- una cola de jobs (Celery, RQ, etc.) seria sobre-ingenieria (YAGNI).
`sync_state.py` (CP) y `asistencia_job.py` (Folios) son singletons globales
a proposito, mismo patron en los dos.

## Folios Fiscales: apartado nuevo e independiente del buscador de CP

Otra tabla (`FolioFiscal`), otro dominio de datos. A proposito se mantiene
simple -- sin importar/exportar folios todavia (ver STATE.md), eso se
agrega en un paso siguiente una vez que se defina como van a llegar los
datos (carga manual, archivo, consulta a un servicio externo, etc.).

## Carga masiva de folios fiscales: mismo patron que el upload de CP

`folios_repo.import_dataframe()` es un port casi directo de
`sellers_repo.import_dataframe()` (alias de columnas normalizados,
modo reemplazar/agregar, mismo endpoint shape `POST /folios/upload`) --
se evito inventar una segunda forma de subir CSV/Excel cuando ya existia
una que funciona bien (DRY). Diferencia clave encontrada y corregida:
`pd.to_datetime(...).dt.date` deja `NaT` (no `None`) en filas sin fecha, y
SQLAlchemy/SQLite no sabe bindear `NaT` -- tumba la sesion completa al
hacer flush (`PendingRollbackError` hasta en la siguiente query del mismo
request). Se arreglo convirtiendo explicitamente `NaT -> None` antes de
armar los objetos `FolioFiscal`. Si se porta este patron a una tabla
nueva con columnas de fecha, replicar esa conversion explicita.

Alias de columnas reconocidos: `folio`/`uuid`/`folio_fiscal`,
`status`/`estatus`/`estado`, `fecha_emision`/`fecha`. Igual que sellers_repo,
`modo=reemplazar` borra toda la tabla antes de insertar; `modo=agregar`
solo inserta (sin dedupe por folio, mismo criterio ya aceptado para
sellers_repo).

## Reglas fundamentales de folios fiscales (confirmadas por el dueno del proyecto, 2026-12-29)

Dos reglas de negocio pedidas explicitamente, implementadas en
`app/folio_format.py` + `app/asistencia_excel.py` + `app/folios_repo.py`:

1. Un folio fiscal SIEMPRE mide 36 caracteres (UUID estandar). Si no, casi
   siempre es un espacio o digito de mas/de menos pegado por error desde el
   Excel -- Pegaso (Estela Recepcion) da error con eso. Se valida SOLO
   longitud, no el formato UUID completo (guiones en su lugar).
   - En "Completar asistencia": un folio con longitud invalida NUNCA se
     manda a buscar a Pegaso -- se marca directo en el Excel de salida
     como "Folio invalido: <motivo>" (ver asistencia_excel.
     folios_con_formato_invalido() + escribir_resultados()).
   - En la carga masiva del catalogo (/folios/upload): el folio SI se
     importa igual (no se pierde el dato), pero el mensaje de exito avisa
     cuantos y cuales no miden 36 caracteres.
2. "No se ha timbrado": cuando Pegaso SI encuentra el folio
   (encontrado=True) pero no trae estatus todavia, la linea transportista
   ya mando el CFDI pero todavia no lo timbra -- caso DISTINTO de "No
   encontrado" (Pegaso no tiene registro del folio en absoluto). Se
   escribe literalmente "No se ha timbrado" en Status para que el usuario
   sepa que solo falta esperar, no investigar un folio perdido.

## Estela Recepcion: una sola sesion continua por lote (REGLA DE SESION confirmada por el dueno del proyecto)

`fetch_folio_status()` recibe la lista COMPLETA de folios de un lote, abre
el navegador UNA vez, el usuario inicia sesion UNA vez, y se buscan TODOS
los folios de ese lote en la misma sesion/pagina sin cerrar nada entre
folio y folio -- el navegador solo se cierra al terminar el lote entero.

Esto ya se probo exhaustivamente y es el diseno CORRECTO, no "optimizar"
reutilizando sesiones entre peticiones separadas ni evitar el login nuevo
cuando ya paso tiempo. Una peticion NUEVA mas tarde (ej. 15 min despues) SI
debe abrir sesion nueva, porque el portal cierra la sesion por inactividad
entre 5 y 10 minutos. Detalle tecnico completo en GOTCHAS.md.

## Sync de CP via Seller Center: bloques de 30 sin tope visible al usuario, no se reducen (2026-12-29)

El usuario puede pegar TODOS los seller_id que quiera en el textarea de
"Sincronizar con Seller Center" -- no hay limite total hacia el usuario.
Internamente la app los sigue procesando en bloques de `MAX_SYNC_BATCH = 30`
(un login completo por bloque). Se investigo si bajar el bloque a 6
mejoraria la confiabilidad (un seller_id especifico fallaba seguido) y la
conclusion fue que NO: el problema es intermitente por cuenta/momento, no
ligado al tamano del bloque -- bloques mas chicos solo suman mas tiempo
total (mas logins completos) sin arreglar nada. Se deja en 30.

Optimizacion de velocidad aplicada el mismo dia: se quito espera
`networkidle` redundante de 15s en dos de los tres puntos de espera del
flujo (fin de `_switch_account` y en `_extract_fulfillment`), reemplazada
por `SETTLE_TIMEOUT_MS = 4000` con try/except. El tercer punto --
`page.goto(HOME_URL)` entre cada seller_id -- se dejo con `networkidle` +
timeout completo a proposito: probado en vivo que acortarlo ahi si rompia
el flujo (el menu de cuenta no alcanzaba a hidratarse). Se agrego un
reintento automatico (una sola vez) en `_process_one` cuando el intento
falla por excepcion/timeout real (no cuando es un "no encontrado" limpio).
Resultado: de ~20-25s/seller_id a ~11-15s/seller_id en pruebas aisladas,
~18-19s/seller_id medido en una corrida real de 2641 ids (el extra viene
del overhead de login por bloque + reintentos reales). Una meta de 7-10s
se evaluo y se descarto: forzarlo mas bajo subia la tasa de fallo a ~30%,
inaceptable para una corrida de miles.

## Componentes UI reutilizables centralizados en `partials/macros.html`

Para no duplicar markup/estilos entre las pantallas de Buscar CP y Folios
Fiscales (que comparten varios patrones: boton de descarga, indicador de
carga):

- `download_button(url, label, done_label, compact, aria_label, input_id)`:
  boton de descarga animado (checkbox + CSS, CSS vive una sola vez en
  `base.html`).
- `hamster_loader(indicator_id, label="Buscando...", size="6px", as_htmx_indicator=true)`:
  animacion de hamster corriendo en una rueda (From Uiverse.io by Nawsome),
  usado como indicador de carga en 4 lugares: buscador de CP, buscador de
  folios, "Sincronizar con Seller Center", "Completar asistencia desde
  Estela Recepcion".
  - `as_htmx_indicator=true` (default): el div lleva clase `htmx-indicator`,
    para usarse con `hx-indicator` en un input/textarea -- htmx lo
    muestra/oculta solo mientras dura la peticion, sin JS extra.
  - `as_htmx_indicator=false`: sin esa clase, para usarse dentro de un
    bloque ya condicionado por Jinja (`{% if job.status == "running" %}`)
    que se refresca por polling -- con `htmx-indicator` parpadearia en
    cada poll en vez de quedarse visible todo el proceso.
