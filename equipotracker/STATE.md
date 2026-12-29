# EquipoTracker -- Estado actual (snapshot 2026-12-29b)

Esto es una foto del momento, no una decision permanente -- actualizar la
fecha y el contenido cada vez que cambie algo importante, no ir acumulando
snapshots viejos sin borrar.

## Hecho y validado (con qa-kitten o pytest)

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
