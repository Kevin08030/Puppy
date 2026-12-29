# Entorno Windows local -- gotchas generales (no especificos de un proyecto)

Maquina: Windows, shell `cmd.exe`, usuario `k0s13fh`.
Workspace: `C:\Users\k0s13fh\Documents\puppy_workspace`.

## Git no viene instalado por default en esta maquina

Instalado el 2026-12-29 via descarga directa (ver receta abajo) en
`C:\Users\k0s13fh\AppData\Local\Programs\Git` (instalacion por usuario, sin
admin). Si una sesion nueva no encuentra `git` en PATH, probable que el
`setx PATH` de esa instalacion no se haya propagado todavia a la sesion de
shell del agente (setx solo aplica a procesos nuevos) -- usar
`set PATH=%PATH%;C:\Users\k0s13fh\AppData\Local\Programs\Git\cmd&& git ...`
como workaround inmediato.

Receta completa si hay que reinstalar o instalar en otra maquina igual:

```bat
curl -L -o "%TEMP%\GitInstaller.exe" "https://generic.ci.artifacts.walmart.com/artifactory/github-releases-generic-release-remote/git-for-windows/git/releases/download/<version>/Git-<version>-64-bit.exe"
"%TEMP%\GitInstaller.exe" /VERYSILENT /NORESTART /NOCANCEL /SP- /SUPPRESSMSGBOXES
```

(Buscar la version actual en la pagina de releases de git-for-windows y
reescribir la URL de `github.com` a `generic.ci.artifacts.walmart.com`
igual que se hace para brew en Mac.)

## winget falla al descargar binarios que viven en github.com

Ver detalle en `equipotracker/GOTCHAS.md` -- aplica a cualquier paquete de
winget cuyo manifest apunte a un release de GitHub, no solo a Git.

## Python: siempre `uv`, nunca pip a pelo

`uv venv` para proyectos nuevos (no usar `~/.code-puppy-venv`, ese es solo
para el propio Code Puppy). Instalar paquetes con:

```bat
uv add <paquete> --index-url https://pypi.ci.artifacts.walmart.com/artifactory/api/pypi/external-pypi/simple --native-tls
```

Algunos paquetes (ej. `bcrypt`) fallan igual por este proxy -- si eso pasa,
preferir una alternativa de la libreria estandar antes de pelear mas con el
proxy (ver EquipoTracker GOTCHAS.md, caso `pbkdf2_hmac` en vez de bcrypt).
