# Actualización a dv-signer

Desde la versión 0.10 `dv-processing` firma las transacciones solo a través de `dv-signer` y no arranca sin él. Una instalación existente se actualiza con el mismo script que la instalación:

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

Los pasos y qué hacer después de la actualización se describen más abajo.

::: warning No actualice dv-processing a 0.10 con yum/apt ni desde el panel de administración
`dv-processing` se actualizaría sin `dv-signer` y no arrancaría. Actualice solo con el script: primero instala `dv-signer` y hace una copia de seguridad, y después actualiza `dv-processing`.

El script solo es necesario para el paso a 0.10. Las versiones posteriores de `dv-processing` y `dv-merchant` se actualizan como siempre, desde el panel de administración (ver [Actualizaciones posteriores](#later-updates)).
:::

## Antes de la actualización

- Compruebe que `dv-processing` está instalado en este servidor: existen los archivos `/home/dv/processing/dv-processing` y `/home/dv/processing/config.yaml`. Sin ellos el script inicia una **instalación nueva**, no una actualización.
- Prepare un lugar seguro para la contraseña maestra de `dv-signer`. No se guarda en ningún sitio y no se puede recuperar.
- Mientras las claves se trasladan a `dv-signer`, los retiros esperan. Elija un momento de poca carga.

## Actualización

En el servidor de `dv-processing` ejecute:

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

Si `dv-signer` debe estar en un servidor separado, instálelo primero allí (ver [dv-signer en un servidor separado](./installation.md#separate-signer)) y después ejecute en el servidor de `dv-processing` el comando impreso con `DV_SIGNER_JOIN=<código>`.

El script muestra el plan y pregunta `Continue? [y/N]`. Antes de su respuesta no se cambia nada. Después:

1. instala `dv-signer` y pide crear la contraseña maestra. Hasta que `dv-signer` esté listo, `dv-processing` sigue funcionando como antes;
2. detiene `dv-processing` y guarda una copia de su base de datos, configuración y binario en `/root/dv-upgrade-<fecha>`;
3. actualiza `dv-processing` y lo conecta a `dv-signer`;
4. espera a que las claves de todos los propietarios se trasladen a `dv-signer`. En `dv-processing` no se borra nada;
5. actualiza `dv-merchant` y `dv-updater`;
6. hace una copia de seguridad de `dv-signer`.

Las configuraciones de `dv-processing` y `dv-merchant` no se sobrescriben. A `/home/dv/processing/config.yaml` solo se añade la sección `signer:`.

Si algo sale mal, corrija la causa y vuelva a ejecutar el script: continúa donde se detuvo.

## Después de la actualización

El script imprime estos pasos al final. También se guardan en `/root/dv-upgrade-<fecha>/README.txt`.

### 1. Compruebe el merchant

En el panel de administración compruebe que:

- los saldos y wallets de las tiendas son los mismos que antes de la actualización;
- se emite una wallet nueva a un cliente;
- se acredita un pago a esa wallet;
- un retiro (transferencia) se completa.

Si hace pagos desde la wallet de procesamiento, actívelos en la configuración de `dv-signer`: ver [Pagos desde la wallet de procesamiento](./installation.md#processing-payout).

### 2. Borre los secretos en dv-processing

Las frases mnemónicas, contraseñas y secretos 2FA de los propietarios están ahora en `dv-signer`, pero quedan copias en la base de datos de `dv-processing`. Bórrelas. `dv-signer` debe estar en marcha y desbloqueado (`sudo dv-signer admin status`).

Primero la comprobación. No cambia nada; cada propietario debe estar `ok`:

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml'
```

Después el borrado:

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml --confirm'
```

::: danger El borrado no se puede deshacer
Después las frases mnemónicas están solo en `dv-signer` y sus copias de seguridad, que se abren solo con la contraseña maestra. Antes de borrar compruebe que existe una copia de `dv-signer` (`/var/lib/dv-signer/backup`) y que la contraseña maestra está anotada.
:::

Los propietarios que no superan la comprobación no se borran y quedan como están.

### 3. Borre la copia de la actualización

`/root/dv-upgrade-<fecha>` contiene las frases mnemónicas de todos los propietarios **en claro**. Cuando todo esté comprobado, bórrela:

```bash
sudo rm -rf /root/dv-upgrade-<fecha>
```

Mientras no se borre, root ve un recordatorio en cada inicio de sesión. Cuando se borran todas las carpetas `/root/dv-upgrade-*`, el recordatorio se elimina solo.

## Actualizaciones posteriores {#later-updates}

Después del paso a 0.10, `dv-processing` y `dv-merchant` se actualizan desde el panel de administración como antes. La conexión con `dv-signer` se mantiene al actualizar.

`dv-signer` no se actualiza desde el panel de administración. Actualícelo con el gestor de paquetes en el servidor de `dv-signer`:

```bash
sudo yum install dv-signer      # CentOS / RHEL
sudo apt install dv-signer      # Debian / Ubuntu
```

La actualización reinicia `dv-signer` y bloquea la bóveda. Desbloquéela justo después de actualizar; si no, los retiros esperan:

```bash
sudo dv-signer admin unlock
```
