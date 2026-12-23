# Poner el sistema en Railway (para abrirlo desde cualquier lugar)

El sistema usa SQLite (un archivo) y guarda fotos, certificados de ARCA y copias de seguridad en carpetas. En Railway
eso exige **un Volume** (disco que no se borra) y **una sola instancia** del servicio (no escalar a más de una).

## Pasos
1. Subir este repositorio a GitHub (ya está) y en Railway: *New Project → Deploy from GitHub repo*.
2. En el servicio: *Settings → Volumes → New Volume* con **Mount path `/data`**.
3. En *Variables* cargar:

| Variable | Valor |
|---|---|
| `DATABASE_URL` | `file:/data/maria-castagno.db` |
| `FOTOS_DIR` | `/data/fotos` |
| `ARCA_DIR` | `/data/arca` |
| `BACKUPS_DIR` | `/data/backups` |
| `TZ` | `America/Argentina/Buenos_Aires` |
| `SIN_DEMO` | `1` (no cargar datos de ejemplo) |
| `ADMIN_USUARIO` | `maria` (o el que quieras) |
| `ADMIN_CLAVE` | una clave inicial (mínimo 8, letras y números). Entra con ella y el sistema le pide elegir otra. |

4. *Settings → Networking → Generate Domain* para tener la dirección `https://….up.railway.app`.
5. Deploy. El comando de arranque (`railway.json`) es `npm run start:nube`: prepara la base (solo agrega lo que falta)
   y arranca el servidor en el puerto que da Railway.
6. Entrar con `ADMIN_USUARIO` / `ADMIN_CLAVE`, elegir la clave propia, y borrar la variable `ADMIN_CLAVE`.

## Cosas importantes
- **Seguridad:** el sistema queda en internet. Usá claves largas, cambiá la inicial ya, y no compartas el link con quien no deba verlo.
  El bloqueo por intentos fallidos y el cierre por inactividad ya están activos.
- **Copias de seguridad:** se guardan en el mismo volumen. Eso protege de errores, no de perder el volumen: descargá una
  copia de vez en cuando (Configuración → Copia de seguridad).
- **Facturación ARCA:** el pedido de certificado (.csr) se genera dentro del sistema y la clave privada queda en `/data/arca`.
  Antes de facturar en serio, probar en *homologación* desde Railway: ARCA puede limitar conexiones desde servidores
  fuera de Argentina y no se pudo verificar desde acá.
- **Una sola instancia:** no subir las réplicas a más de 1 (SQLite no es para varios servidores a la vez).
