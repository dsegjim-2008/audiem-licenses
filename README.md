# Estado y actualizaciones

Repositorio público. Lo lee cada instalación: no pongas fichas, DNI, claves ni el código de la aplicación.

El programa pide:

- `status.json` — licencias anuladas, y módulos encendidos o apagados
- `updates/latest.json` — versión del instalador. Al abrir, el programa la compara y, si hay una más nueva, pide reiniciar

Los módulos (pacientes, agenda, pruebas, inventario, facturas) van todos en el instalador. La licencia y `status.json` deciden cuáles se ven.

## Qué no va aquí

- Código del programa (repo privado)
- La clave privada Ed25519 (`%USERPROFILE%\.audiem\license-keys\ed25519.pem`)
- El JSON de licencia de un gabinete (`*.license.json`): se carga en Ajustes

## Primera vez

Desde el repo del código, con la clave privada ya creada:

```powershell
node scripts/license-sign.mjs status --empty --out "C:\Users\dasej\Desktop\audiem-licenses\status.json"
```

## Encender o apagar un módulo

No hace falta reinstalar. Firma el estado y sube `status.json` a `main`. El programa lo mira al entrar.

```powershell
node scripts/license-sign.mjs status --id <uuid> --on tests --merge "C:\Users\dasej\Desktop\audiem-licenses\status.json" --out "C:\Users\dasej\Desktop\audiem-licenses\status.json"
node scripts/license-sign.mjs status --id <uuid> --off billing --merge "C:\Users\dasej\Desktop\audiem-licenses\status.json" --out "C:\Users\dasej\Desktop\audiem-licenses\status.json"
```

`--on tests` muestra Pruebas. `--off billing` esconde Facturas. `--revoke` deja la licencia en solo consulta.

## Publicar una versión

Desde `gabinete/`, con `version` subida en `src-tauri/tauri.conf.json`:

```
npm run release:desktop
npm run publish:update -- --notes "Qué cambia"
npm run publish:update -- --notes "Qué cambia" --publish
```

El primero crea el instalador firmado con la clave de actualizaciones (`%USERPROFILE%\.audiem\updater-keys\gabinete-updater.key`, nunca en un repositorio). El segundo enseña lo que va a subir. El tercero crea el release `v<versión>` con `Gabinete_<versión>_x64-setup.exe` y sube `updates/latest.json` a `main`.

Hasta que `updates/latest.json` exista, el programa abre igual y no pide actualizar. Si se pierde la clave, los programas instalados ya no aceptan actualizaciones: hay que crear otra y reinstalar a mano una vez.
