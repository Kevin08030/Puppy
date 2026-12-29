#  Tu cerebro (de Manzanita)

Este repo es la memoria externa de Code Puppy (Manzanita) para los proyectos
de `puppy_workspace`. La idea: en vez de releer todo el codigo fuente desde
cero cada vez que arranca una sesion nueva (gastando la mitad del presupuesto
de tokens solo en "ponerse al dia"), este repo guarda un resumen vivo de
arquitectura, decisiones ya tomadas, y gotchas ya resueltos -- para arrancar
sabiendo en vez de adivinando.

## Como usar esto (para Code Puppy)

Al empezar una sesion nueva sobre un proyecto que ya tiene carpeta aqui,
lee primero `<proyecto>/OVERVIEW.md`, `<proyecto>/DECISIONS.md` y
`<proyecto>/GOTCHAS.md` antes de ponerte a explorar el codigo fuente linea
por linea. Si algo no cuadra con lo que encuentres en el codigo real, el
codigo manda (esto es un resumen, puede quedarse desactualizado) -- pero
avisa para actualizar el archivo correspondiente.

Al terminar un cambio importante (una decision de diseno, un bug raro ya
resuelto, un cambio de arquitectura), actualiza el archivo correspondiente
aqui ANTES de cerrar la tarea. No dupliques: si algo ya esta documentado,
edita en vez de agregar un parrafo nuevo diciendo lo mismo distinto.

## Proyectos

- [`equipotracker/`](./equipotracker/) -- EquipoTracker: tracker de tareas +
  buscador de CP de sellers + buscador/asistencia de Folios Fiscales.
  FastAPI + HTMX + Tailwind + SQLite, vive en
  `C:\Users\k0s13fh\Documents\puppy_workspace\EquipoTracker`.
- [`entorno-windows/`](./entorno-windows/) -- gotchas del entorno Windows
  local (proxy, winget, git, uv) que aplican a cualquier proyecto, no solo
  a EquipoTracker.

## Reglas de este repo

- **Nunca** contraseñas, tokens, API keys, ni datos reales de sellers/folios
  aqui -- solo arquitectura y decisiones. Si hace falta documentar una
  credencial, documenta DONDE vive (ej. ".env, variable X") nunca el valor.
- Mantener cada archivo corto y al grano. Si un archivo crece mucho, se
  parte en subarchivos dentro de la misma carpeta del proyecto.
