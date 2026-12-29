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
  especificado, el dueno del proyecto estaba ocupado cargando CPs nuevos
  cuando lo pidio)**: tercer flujo de Folios Fiscales, 100% basado en
  archivo Excel, SIN Playwright/portal:
  - El Excel trae folios fiscales + una columna de "boton" rojo/verde.
  - Verde = folio ya pagado (no hace falta sacar nada mas de esa fila).
  - Rojo = folio NO pagado todavia -- para ESTOS SI se debe jalar una
    columna de "fecha de pago" (la fecha programada/esperada).
  - Un folio que se busca pero no aparece en el Excel -> marcar algo como
    "No se ve aun" (texto exacto a decidir, el dueno dejo la redaccion
    abierta: "como tu creas que sea mas conveniente").
  - Preguntas abiertas antes de codear (pendientes de confirmar con el
    dueno del proyecto): como se distingue rojo/verde en el archivo real
    (color de relleno de celda, texto en la columna, imagen/icono
    insertado, o dos columnas tipo checkbox) -- idealmente pedir un
    archivo de ejemplo real; nombre/alias exacto de la columna "fecha de
    pago"; si el usuario sube un archivo cada vez (como asistencia) o hay
    un "maestro" fijo; si se busca una LISTA de folios contra ese Excel
    (como asistencia: tu lista + el maestro) o el Excel ya trae los folios
    de interes y solo hay que parsearlo entero; en que parte de la UI vive
    (nueva tarjeta en la pestana Folios Fiscales, nombre por definir).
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
