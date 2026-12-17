# Módulos de la aplicación

## Módulos principales

La aplicación consta de cuatro módulos:

- `dv-merchant` — el servidor web, el formulario de pago y el panel de control, la integración con exchanges y toda la lógica de negocio: proyectos, wallets de clientes, webhooks a la tienda, reglas de reenvío de la criptomoneda recibida.
- `dv-processing` — el trabajo con las blockchains: crea direcciones de wallets, sigue los pagos entrantes, construye y envía transacciones por encargo de `dv-merchant`. Desde la versión 0.10 no guarda claves: cada transacción se firma a través de `dv-signer`.
- `dv-signer` — la bóveda de claves. Guarda cifradas las frases mnemónicas de los propietarios y firma transacciones a petición de `dv-processing`. Las claves están cifradas con una contraseña maestra que no se guarda en ningún sitio: después de cada reinicio hay que desbloquear la bóveda (`sudo dv-signer admin unlock`). Los retiros a direcciones arbitrarias y los cambios de la lista de wallets frías se confirman con un código 2FA que comprueba el propio `dv-signer`.
- `dv-updater` — actualización automática de `dv-merchant` y `dv-processing`. Se gestiona desde `dv-merchant`.

`dv-signer` puede instalarse en el mismo servidor que los demás módulos o en uno separado. En el mismo servidor escucha solo en `127.0.0.1`. En un servidor separado solo `dv-processing` se conecta a él, con certificados verificados por ambas partes (ver [Instalación](../installation/installation.md)).

## Paquetes adicionales

El ecosistema ofrece paquetes y herramientas adicionales que pueden usarse para instalar y configurar servicios auxiliares (PostgreSQL, Redis, etc.). Su composición y métodos de instalación pueden variar según el sistema operativo y la compilación concreta de la aplicación.

## Ubicación de las aplicaciones y permisos de usuario

`dv-merchant`, `dv-processing` y `dv-updater` se instalan en el directorio `/home/dv`. Para ellos se crea automáticamente el usuario del sistema `dv:dv`, que ejecuta los servicios y es dueño de los archivos de configuración.

`dv-signer` se ejecuta con un usuario del sistema propio, `dv-signer`, y se ubica en directorios del sistema:

| Ruta | Uso |
|---|---|
| `/usr/bin/dv-signer` | ejecutable |
| `/etc/dv-signer/config.yaml` | configuración |
| `/etc/dv-signer/tls/` | certificado y clave del servidor |
| `/var/lib/dv-signer/db` | bóveda de claves cifrada |
| `/var/lib/dv-signer/backup` | copias de seguridad cifradas |
| `/run/dv-signer/admin.sock` | socket para los comandos `dv-signer admin`; tienen acceso root y el grupo `dv-signer-admin` |

Servicios como PostgreSQL y Redis se instalan con las herramientas estándar del sistema operativo o con las herramientas de automatización incluidas con la aplicación. Usan cuentas del sistema normales y puertos estándar (salvo que la configuración indique otro puerto).
El inicio automático de los servicios se gestiona mediante `systemd`.
