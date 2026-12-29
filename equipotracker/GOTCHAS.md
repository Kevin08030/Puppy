# EquipoTracker -- Gotchas (ya resueltos, no los vuelvas a investigar)

## Estela Recepcion (portal de pagos, CFDI) rechaza login automatizado

El portal rechaza login via Playwright con usuario+password aunque las
credenciales sean correctas (confirmado exhaustivamente: credenciales
correctas via login manual, con y sin trucos anti-deteccion headless --
mismo resultado "Usuario/Contraseña no validos"). Tampoco funciona guardar
`storage_state` en disco y reusarlo minutos despues en un navegador headless
nuevo -- el portal invalida la sesion muy rapido (timeout corto, tipico de
plataformas de pago).

Solucion que SI funciona: una sola sesion de navegador continua por lote
completo, con el humano logueandose manualmente una vez al inicio (ver
DECISIONS.md "Estela Recepcion: una sola sesion continua por lote"). El
portal cierra la sesion por inactividad entre 5 y 10 minutos -- eso ya esta
reflejado en el docstring de `app/estela_sync.py`, es comportamiento
esperado del portal, no un bug de la app.

## Windows + `uv run uvicorn --reload`: el reload a veces no recoge cambios

En este entorno, despues de editar un template o un .py, el `--reload` de
uvicorn a veces no se entera del cambio de verdad (o el navegador sirve
version vieja por timing). Patron seguro usado en esta sesion: matar el
proceso uvicorn viejo (`taskkill /F /PID <pid> /T`) y levantar uno nuevo en
background, en vez de confiar ciegamente en el autoreload, sobre todo antes
de mandar a qa-kitten a validar algo visual. Verificar con
`curl -s -o nul -w "STATUS:%{http_code}\n" http://127.0.0.1:8030/login`
que el server nuevo ya responde antes de probar.

## Instalar software en Windows cuando `github.com` esta bloqueado

`winget install` para paquetes que descargan su binario directo de
`github.com` (ej. Git for Windows) falla con
`InternetOpenUrl() failed / 0x80072eff` aunque se pongan las variables
`HTTP_PROXY`/`HTTPS_PROXY` (winget usa WinINet, no siempre respeta esas
variables para la descarga del release en si).

Solucion: descargar el instalador directo con `curl`, reescribiendo la URL
de `https://github.com/...` a
`https://generic.ci.artifacts.walmart.com/artifactory/github-releases-generic-release-remote/...`
(mismo patron que ya aplica para brew en Mac), y correr el instalador
manualmente. Para Git for Windows especificamente, el instalador silencioso
(`/VERYSILENT /NORESTART /NOCANCEL /SP- /SUPPRESSMSGBOXES`) instala por
default en `%LOCALAPPDATA%\Programs\Git` (sin necesitar admin/UAC) -- tarda
varios minutos en extraer el arbol de MSYS2, no esta trabado aunque el uso
de memoria no crezca mucho entre checks; mejor correrlo en background y
sondear con `tasklist | findstr git` en vez de un solo comando con timeout
largo.

Nota: `setx PATH "%PATH%;<ruta nueva>"` solo aplica a procesos NUEVOS que
arranquen despues del cambio -- no a la sesion de shell ya abierta del
agente. Para usar el binario en la misma sesion, anteponer
`set PATH=%PATH%;<ruta>&& <comando>` en cada llamada hasta la proxima
sesion.

## Sync de CP via Seller Center: zombie de uvicorn --reload durante un job largo (2026-12-29)

Cuando hay un hilo de background corriendo (el sync de CP con Playwright,
que tarda horas), `--reload` de uvicorn a veces deja un proceso ZOMBIE
escuchando en el MISMO puerto ademas del nuevo -- confirmado con
`netstat -ano` mostrando 2 PIDs LISTENING en el mismo puerto. Las
peticiones se reparten al azar entre el viejo y el nuevo proceso, dando
resultados inconsistentes (parece que "se congela" o pierde progreso).

Fix: matar por PID explicito (`taskkill /PID <pid> /F`); si `netstat`
sigue mostrando LISTENING con un PID que `tasklist` ya no reconoce (socket
fantasma que Windows tarda en soltar), no perder tiempo peleando con eso --
saltar a un puerto nuevo consecutivo y seguir. Regla operativa clave: NUNCA
reiniciar el server ni tocar codigo mientras un sync este corriendo --
`sync_job`/`sync_state` es un singleton en memoria del proceso, un restart
borra el progreso del job completo.

## Sync de CP: el clic de "cambiar cuenta" a veces se queda en hover (2026-12-29)

En `app/seller_center_sync.py`, el clic sobre la fila de resultado en el
modal "Cambiar cuentas" a veces NO registra -- el modal se queda abierto y
la cuenta de arriba no cambia (confirmado con capturas: texto de cuenta
identico antes/despues, badge "Active" visible pero sin reaccionar al
clic). Mitigacion aplicada: `clickable.first.click(force=True)` en vez de
`.click()` normal (bypassa los checks de "actionability" de Playwright).
Ayuda mas no resuelve al 100% -- es intermitente y no esta ligado al
tamano del lote ni a cuantas cuentas se han cambiado antes en la misma
sesion (se investigo esa teoria y no se sostuvo: el mismo seller_id fallo
en la misma posicion relativa en corridas de distinto tamano).

## Sync de CP: laptop corporativa de Walmart no deja desactivar suspension al cerrar tapa

`powercfg /setacvalueindex ... LIDACTION 0` (poner "no hacer nada" al
cerrar la tapa) responde "Hay una configuracion de invalidacion de
directiva de grupo para esta combinacion" -- IT fuerza la suspension al
cerrar tapa via Group Policy, no se puede ni se debe evadir localmente. Si
se necesita dejar un job largo (sync de CP, horas) corriendo desatendido,
la laptop debe quedarse con la TAPA ABIERTA y conectada a la corriente; no
hay forma de que siga corriendo con la tapa cerrada en este equipo.

## `bcrypt` no se puede instalar via el proxy interno de Walmart (para este proyecto)

Se intento usar `bcrypt` para hashear contraseñas y fallo por el proxy de
paquetes de pypi interno. Solucion usada: `hashlib.pbkdf2_hmac` de la
libreria estandar de Python (ver `app/security.py`), sin dependencias
externas. Si en otro proyecto se necesita `bcrypt`/`argon2` de verdad, sumar
`--index-url https://pypi.ci.artifacts.walmart.com/artifactory/api/pypi/external-pypi/simple --native-tls`
a `uv add` y probar ahi primero.
