# EquipoTracker -- Overview

Tracker de tareas y proyectos tipo kanban para equipos chicos (2-10
personas), con dos apartados adicionales embebidos en el mismo dashboard:
un buscador de CP de sellers (ex `seller_cp_finder`) y un buscador/asistencia
de Folios Fiscales. Hecho con FastAPI + HTMX + Tailwind (CDN) + SQLite --
sin build step, sin frameworks pesados de frontend.

Ruta local: `C:\Users\k0s13fh\Documents\puppy_workspace\EquipoTracker`

## Que hace

- **Tareas/proyectos**: tablero kanban (Por hacer / En progreso / Bloqueado /
  Hecho), drag-and-drop, comentarios, dashboard con resumen ejecutivo.
- **Buscar CP** (pestana "Buscar CP"): busca sellers por seller_id/CP/
  ciudad/estado, carga lotes desde CSV/Excel, sincroniza en vivo contra
  Seller Center (Playwright) para traer el CP real de un seller, completa
  Ciudad/Municipio/Estado/FFC/DS contra un catalogo local, exporta a Excel,
  guarda historial de cada corrida de sincronizacion.
- **Folios Fiscales** (pestana "Folios Fiscales"): dos cosas en la misma
  pestana --
  1. "Buscar folios fiscales": buscador simple por folio/status sobre la
     tabla `FolioFiscal`. Hoy la tabla esta vacia -- todavia no existe un
     flujo de carga masiva de folios (ver STATE.md).
  2. "Completar asistencia desde Estela Recepcion": subes un Excel de
     asistencia, la app busca cada folio (UUID) en el portal de pagos
     Estela Recepcion via Playwright, y regresa el mismo Excel con
     Status/Timbrado llenos. Corre en un hilo aparte con progreso via htmx
     polling. Guarda cada corrida en `AsistenciaRun` para que cualquiera
     del equipo descargue el resultado despues.
- **Auth**: login con correo + contrasena (PBKDF2-HMAC-SHA256, libreria
  estandar, sin dependencias externas). Alta de cuenta nueva "reclama" un
  usuario existente por nombre si ya tenia tareas asignadas (no duplica).
  Hay un flag `is_admin` en `User` (ver DECISIONS.md).

## Como correrlo

```bat
uv sync
uv run uvicorn app.main:app --reload --host 127.0.0.1 --port 8030
```

Abre `http://127.0.0.1:8030`. La base SQLite (`equipo_tracker.db`) se crea
sola la primera vez. Migraciones de columnas nuevas (ej. `email`,
`password_hash`, `is_admin`) corren solas al arrancar si la base ya existia.

El buscador de CP necesita `data/cp_master.xlsb` (no versionado en git,
copiar manualmente). Sin el, Buscar/Cargar siguen funcionando, pero
"Completar catalogo" no tiene de donde sacar Ciudad/Municipio/Estado/FFC/DS.

Para que "Sincronizar con Seller Center" funcione de verdad: copiar
`.env.example` a `.env` con `SELLER_CENTER_URL/USER/PASSWORD`, e instalar
el navegador de Playwright una vez (`uv run playwright install chromium`).
Sin esto, el resto de Buscar CP funciona igual; solo Sincronizar muestra un
error claro en vez de fallar feo.

Para "Completar asistencia desde Estela Recepcion" hace falta una cuenta de
ese portal -- ver GOTCHAS.md sobre por que el login ahi es manual, no
automatico.

## Como correr los tests

```bat
uv run pytest -q
```

38 tests a la fecha de este documento. Usan SQLite en memoria, nunca tocan
`equipo_tracker.db`.

## Estructura (resumen, ver codigo para detalle fino)

```
app/
  main.py                 punto de entrada FastAPI
  database.py             engine + sesion SQLAlchemy + migraciones ligeras
  models.py               User, Project, Task, Comment, Seller, SyncRun,
                           FolioFiscal, AsistenciaRun
  deps.py                 usuario actual via cookie + require_admin()
  security.py             hash de password (PBKDF2-HMAC-SHA256)
  templating.py           instancia compartida de Jinja2Templates
  cp_lookup.py            enriquecimiento CP -> Ciudad/Municipio/Estado/FFC/DS
  sellers_repo.py         datos de sellers (buscar/importar/exportar/historial)
  folios_repo.py          datos de folios fiscales + historial de asistencia
  enrichment.py           orquesta sellers_repo + cp_lookup
  exporter.py             genera el .xlsx de "Buscar CP"
  asistencia_excel.py     lee/escribe el Excel de asistencia (Status/Timbrado)
  asistencia_job.py       estado del job de "Completar asistencia" (hilo aparte)
  estela_sync.py          automatizacion Playwright contra Estela Recepcion
  seller_center_sync.py   automatizacion Playwright contra Seller Center
  sync_state.py           estado del job de "Sincronizar" CP (hilo aparte)
  routers/
    auth.py               login / crear cuenta / logout
    sellers.py             /cp/search, /cp/upload, /cp/sync, /cp/completar, /cp/export
    folios.py              /folios/search, /folios/asistencia/*
    dashboard.py           resumen ejecutivo + arma el contexto de las 4 pestanas
    projects.py            crear proyectos, ver tablero
    tasks.py               crear/editar/borrar tareas, drag-and-drop, comentarios
  templates/
    base.html              layout + CSS compartido (incluye animacion del hamster)
    dashboard.html          las 4 pestanas (Resumen/Buscar CP/Folios Fiscales/Proyectos)
    partials/macros.html    macros reutilizables: download_button, hamster_loader
tests/
  test_api.py, test_sellers.py, test_auth.py, test_folios.py,
  test_asistencia_excel.py, test_asistencia_upload.py
```
