# EquipoTracker -- Estado actual (snapshot 2026-12-29c)

Esto es una foto del momento, no una decision permanente -- actualizar la
fecha y el contenido cada vez que cambie algo importante, no ir acumulando
snapshots viejos sin borrar.

## Hecho y validado (con qa-kitten o pytest)

- **Sync de CP via Seller Center, velocidad + confiabilidad (NUEVO,
  2026-12-29)**: ver DECISIONS.md y GOTCHAS.md para el detalle tecnico
  completo. Resumen: `MAX_SYNC_BATCH` sigue en 30 (sin tope hacia el
  usuario, el textarea acepta la lista completa). Reintento automatico
  agregado en `_process_one`. Click de cambio de cuenta ahora usa
  `force=True`. 55 tests pasando (`uv run pytest -q`).
- **EN CURSO (arranco 2026-12-29 ~15:20, deberia terminar 2026-12-30 por
  la manana/mediodia si no se interrumpe)**: corrida real del dueno del
  proyecto con 2641 seller_id en el servidor local puerto 8038, laptop
  dejada con la tapa ABIERTA y conectada a la corriente (politica de IT de
  Walmart impide dejarla con la tapa cerrada -- ver GOTCHAS.md). Ritmo
  real medido: ~18-19s/seller_id, ETA total ~13-14 horas. PENDIENTE para
  la proxima sesion: cuando el dueno reporte que termino, juntar la lista
  de seller_id "no encontrado"/error e investigarlos uno por uno a detalle
  (confirmado con 103139107/minlixinMX que un "no encontrado" puede en
  realidad SI tener CP valido -- fue timing de la automatizacion, no falta
  de dato real -- asi que no asumir que estan realmente sin CP sin
  investigar primero).

- **Carga masiva de folios fiscales (NUEVO)**: `POST /folios/upload` --
  mismo patron que `/cp/upload` (CSV/Excel, alias de columnas, modo
  reemplazar/agregar). `folios_repo.import_dataframe()` reconoce
  folio/uuid, status/estatus/estado, fecha_emision/fecha. Filas sin folio
  se descartan. Form visible en la pestana "Folios Fiscales" bajo un
  `<details>` igual al de Buscar CP.
- **Reglas de folios fiscales (NUEVO)**: folio debe medir 36 caracteres
  (si no, se marca "Folio invalido: ..." y NUNCA se busca en Pegaso dentro
  de "Completar asistencia"; en la carga masiva del catalogo se importa
  igual pero se avisa en el mensaje). Y "No se ha timbrado" quedo como
  status distinto de "No encontrado" cuando Pegaso encuentra el folio pero
  sin estatus/CFDI todavia. 50 tests pasando (12 nuevos en total entre las
  dos features de esta sesion).
- Auth con correo + password, alta de cuenta, "reclamo" de usuario existente
  por nombre. 38 tests (`uv run pytest -q`) pasando.
- Cuenta "Chino" (`Kevin.Yael.Soto@walmart.com`, id 1) marcada como
  `is_admin = True`. `require_admin()` existe en `deps.py` pero no protege
  ninguna ruta todavia (pendiente de decidir que se restringe).
- Badge "Admin" visible en la barra superior del dashboard para esa cuenta.
- Buscador de CP (pestana "Buscar CP"): buscar/cargar/sincronizar/completar
  catalogo/exportar, con hamster de carga en el textarea de busqueda y en
  el progreso de "Sincronizar con Seller Center" (reemplazo el puntito
  ambar parpadeante).
- Pestana "Folios Fiscales": tarjeta "Buscar folios fiscales" (antes el
  backend ya pasaba los datos pero el HTML nunca incluia el partial -- ya
  conectada) + tarjeta "Completar asistencia desde Estela Recepcion", ambas
  con el mismo hamster de carga (el de asistencia tambien reemplazo su
  puntito ambar).
- Componente de boton de descarga animado reutilizado en export de CP y
  descarga de asistencia completada.

## Pendiente / ideas para siguiente paso

- **NUEVO apartado pedido (2026-12-29, AUN NO IMPLEMENTAR -- solo
  especificado y platicado en el chat, el dueno del proyecto estaba
  ocupado cargando CPs nuevos en otra sesion cuando lo pidio; dijo
  explicitamente "guarda todo en tu cerebro para manana")**: tercer flujo
  de Folios Fiscales, pero cruzando contra un archivo de **SAP** (no
  contra Pegaso/Estela Recepcion, sin Playwright para este flujo):

  - **Dos apartados/inputs separados** en la tarjeta nueva:
    1. Subir el **archivo de SAP** (trae folios + columna de icono
       insertado rojo/verde + columna "fecha de pago" + columna "fecha de
       contabilizacion").
    2. Subir el **archivo de asistencia** (mismo tipo de archivo que ya se
       usa en "Completar asistencia desde Estela Recepcion" -- columna
       UUID/folio fiscal).
  - **Proceso**: cruzar los folios de la asistencia contra el archivo de
    SAP, y devolver la asistencia RELLENADA (mismo espiritu que el flujo
    de Estela: subes, proceso, descargas el mismo archivo completado).
  - **Regla del icono verde**: folio ya pagado -- no hace falta sacar nada
    mas de esa fila (no se jala fecha de pago ni de contabilizacion).
  - **Regla del icono rojo**: folio NO pagado todavia -- para ESTOS SI se
    debe jalar la columna "fecha de pago" (el dueno confirmo que la
    columna se llama literalmente "fecha de pago", sin alias raros).
  - **Columna extra importante**: "fecha de contabilizacion" -- tambien
    hay que jalarla (el dueno no especifico aun si aplica solo a rojo,
    solo a verde, o a ambos -- PREGUNTAR antes de implementar).
  - **Folio que no aparece en el archivo de SAP** -> marcar algo como
    "No se ve aun" (redaccion exacta abierta, el dueno dijo "como tu creas
    que sea mas conveniente" -- mismo espiritu que "No encontrado"/"No se
    ha timbrado" del flujo de Estela).
  - **CLAVE TECNICA -- el icono es una IMAGEN INSERTADA en la celda**, NO
    color de relleno ni texto ni data bar/icon-set de Excel (confirmado
    explicitamente por el dueno: "es un icono insertado"). openpyxl por
    defecto NO lee imagenes ancladas a celdas de forma trivial -- hay que
    investigar como extraer a que fila/celda esta anclada cada imagen
    (openpyxl expone `ws._images` con `.anchor` que normalmente trae la
    celda ancla, pero conviene confirmarlo con el archivo real antes de
    asumir nada). **El dueno va a mandar imagenes/capturas de ejemplo del
    archivo real -- ESO llega en la proxima sesion, úsalo antes de
    escribir una sola linea de parsing de este archivo.**
  - Preguntas que quedaron respondidas: es un archivo que el USUARIO sube
    cada vez (no hay maestro fijo en disco); la columna "fecha de pago" se
    llama tal cual.
  - Preguntas que siguen abiertas: nombre de la tarjeta/UI para este
    tercer flujo (sugerido por mi: "Completar asistencia desde SAP", pero
    sin confirmar); si "fecha de contabilizacion" aplica a ambos casos
    (rojo y verde) o solo a uno; como se ve exactamente la columna del
    icono en la hoja real (nombre de columna, si hay una fila de
    encabezados variable como en el Excel de asistencia o es fija).
- Decidir si `require_admin()` se usa para algo concreto (borrar proyectos,
  gestionar usuarios) o se queda disponible sin usar por ahora.
- Validar visualmente con qa-kitten el flujo completo de "Completar
  asistencia desde Estela Recepcion" de principio a fin con un Excel real
  (hasta ahora solo se valido por render directo de plantilla + Jinja, no
  con el navegador real, porque requiere login manual en el portal).
- Nota menor: el docstring de `tests/test_folios.py` (previo a este cambio)
  decia que el dashboard "ya no muestra el buscador generico de folios" --
  eso estaba desactualizado, el HTML SI lo incluye (confirmado leyendo
  `dashboard.html` directamente). El codigo manda; si alguien vuelve a ver
  esa frase en el repo, ignorarla.
