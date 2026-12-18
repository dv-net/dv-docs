# Instalación

El script instala PostgreSQL, Redis, `dv-signer`, `dv-processing`, `dv-merchant` y `dv-updater`.

Si `dv-processing` ya está instalado en el servidor, el script no lo reinstala sino que lo actualiza: ver [Actualización a dv-signer](./upgrade.md).

## Instalación en un servidor

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

`dv-signer` guarda las claves de los propietarios y firma las transacciones. En el mismo servidor que `dv-processing` escucha solo en `127.0.0.1` y no es accesible desde fuera.

Durante la instalación el script pide crear la **contraseña maestra de `dv-signer`** (12 caracteres o más). Con ella se cifran todas las claves de los propietarios.

::: danger La contraseña maestra no se guarda en ningún sitio y no se puede recuperar
Guárdela en un lugar seguro. Sin ella no se pueden abrir las claves de `dv-signer` ni sus copias de seguridad.
:::

Si hay un firewall activo, abra los puertos 80 y 443.

## dv-signer en un servidor separado {#separate-signer}

Las claves pueden estar en un servidor separado al que solo se conecta `dv-processing`.

1. En el servidor de `dv-signer` ejecute el comando de abajo. `dv-processing` se conectará a él por la primera IP del servidor. Para otra dirección (por ejemplo, un nombre DNS) añada `DV_SIGNER_HOST=<host>` antes de `bash -c`.

   ```bash
   sudo DV_SIGNER_ONLY=1 bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

   El script instala `dv-signer`, pide la contraseña maestra e imprime el comando para el segundo servidor con un código de conexión de un solo uso (`dvs1-…`). El código es válido durante 2 horas.

2. En el servidor de `dv-processing` y `dv-merchant` ejecute el comando impreso:

   ```bash
   sudo DV_SIGNER_JOIN=<código> bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

El código contiene la dirección de `dv-signer`, la huella de su certificado y un secreto de un solo uso. No se copian claves ni certificados entre los servidores.

Abra el puerto de `dv-signer` (9443 por defecto) en el firewall **solo para el servidor de `dv-processing`**. El puerto se cambia con `DV_SIGNER_PORT`.

Si el código ha caducado, cree uno nuevo en el servidor de `dv-signer`:

```bash
sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
```

## Conexión manual de dv-processing a dv-signer {#manual-join}

Desde la versión 0.10 `dv-processing` no arranca sin `dv-signer`. Los paquetes `dv-processing` y `dv-merchant` pueden instalarse antes, pero `dv-processing` funciona solo después de conectarse a un `dv-signer` instalado y desbloqueado. `dv-merchant` emite wallets y hace retiros a través de `dv-processing`, así que también funciona solo después de eso.

Normalmente el script conecta `dv-processing` por sí mismo. Conéctelo manualmente si el script termina con:

```
Installation completed, but dv-processing is not connected to dv-signer yet
```

Ocurre, por ejemplo, cuando el script se ejecuta sin terminal y no puede pedir la contraseña maestra, o cuando el código de conexión ha caducado.

1. Prepare `dv-signer`. En un servidor nuevo cree la bóveda (pedirá la contraseña maestra); en uno existente desbloquéela:

   ```bash
   sudo dv-signer admin init      # bóveda nueva
   sudo dv-signer admin unlock    # bóveda existente
   ```

2. Cree un código de conexión en el servidor de `dv-signer`. En `--addr` indique la dirección a la que se conecta `dv-processing`:

   ```bash
   # dv-signer en el mismo servidor
   sudo dv-signer admin join-token --addr 127.0.0.1:9443 --replace

   # dv-signer en un servidor separado
   sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
   ```

   El comando imprime un código de un solo uso `dvs1-…`.

3. Conecte `dv-processing` en su servidor y reinícielo:

   ```bash
   cd /home/dv/processing && sudo ./dv-processing signer join -c config.yaml <código>
   sudo chown -R dv:dv /home/dv/processing/signer
   sudo systemctl restart dv-processing
   ```

`signer join` verifica `dv-signer` por la huella del certificado incluida en el código, registra `dv-processing` en él y añade la sección `signer:` a `config.yaml`. El resto de la configuración no cambia.

## Después de la instalación

Abra en el navegador `http://<IP del servidor>` o un dominio vinculado a esa IP y termine la configuración. Cómo vincular un dominio: [Enlace de dominios](./domain-linking.md).

## Desbloquear dv-signer después de un reinicio

Después de cada reinicio de `dv-signer` o del servidor la bóveda de claves queda bloqueada. Mientras está bloqueada, `dv-processing` no puede firmar transacciones y los retiros esperan. Desbloquéela con la contraseña maestra:

```bash
sudo dv-signer admin unlock
```

Estado de la bóveda:

```bash
sudo dv-signer admin status
```

## Copias de seguridad de dv-signer

```bash
sudo dv-signer admin backup
```

La copia está cifrada con la contraseña maestra y se guarda en `/var/lib/dv-signer/backup`. Copie regularmente las copias a otro servidor o soporte.

## Pagos desde la wallet de procesamiento {#processing-payout}

Por defecto `dv-signer` no firma transferencias desde la wallet de procesamiento a direcciones arbitrarias: esos pagos no se pueden confirmar con un código 2FA, así que se rechazan. Si hace pagos desde la wallet de procesamiento, permítalos en la configuración de `dv-signer` en su servidor.

::: warning Pagos sin código 2FA
Con esta opción `dv-signer` firma cualquier transferencia desde la wallet de procesamiento sin código 2FA. Si el servidor de `dv-processing` se ve comprometido, un atacante puede sacar todo lo que hay en la wallet de procesamiento. Las wallets calientes y frías no se ven afectadas. Mantenga en la wallet de procesamiento solo la cantidad necesaria para los pagos.
:::

Añada la sección `policy` a `/etc/dv-signer/config.yaml`, compruebe la configuración y reinicie `dv-signer`. Tras el reinicio la bóveda queda bloqueada; desbloquéela:

```bash
sudo nano /etc/dv-signer/config.yaml
```

```yaml
policy:
  external:
    processing_payout: true
```

```bash
sudo dv-signer config validate -c /etc/dv-signer/config.yaml
sudo systemctl restart dv-signer
sudo dv-signer admin unlock
```

La misma opción permite activar direcciones Tron externas desde la wallet de procesamiento. Las wallets propias se activan también sin ella.

## Parámetros del script

Los parámetros se indican como variables de entorno antes de `bash -c`:

| Variable | Significado |
|---|---|
| `DV_SIGNER_ONLY=1` | instalar solo `dv-signer` |
| `DV_SIGNER_HOST=<host>` | nombre DNS o IP del servidor de `dv-signer`, junto con `DV_SIGNER_ONLY` |
| `DV_SIGNER_PORT=<puerto>` | puerto de `dv-signer`, 9443 por defecto |
| `DV_SIGNER_JOIN=<código>` | conectarse a `dv-signer` en otro servidor |
| `DV_UPGRADE=1` | actualizar sin pedir confirmación |

Sin terminal (por ejemplo, desde un sistema de automatización) el script no puede pedir la contraseña maestra. La bóveda queda entonces sin inicializar y el script imprime los comandos que hay que ejecutar manualmente.
