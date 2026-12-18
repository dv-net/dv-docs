# Application modules

## Basic modules

The application consists of four modules:

- `dv-merchant` — the web server, the payment form and the control panel, exchange integrations and all the business logic: projects, customer wallets, webhooks to the store, rules for forwarding the received cryptocurrency.
- `dv-processing` — works with the blockchains: creates wallet addresses, tracks incoming payments, builds and sends transactions on behalf of `dv-merchant`. From version 0.10 on it keeps no keys: every transaction is signed through `dv-signer`.
- `dv-signer` — the key vault. Keeps the owner mnemonics encrypted and signs transactions at the request of `dv-processing`. The keys are encrypted with a master password that is not stored anywhere: after every restart the vault has to be unlocked (`sudo dv-signer admin unlock`). Withdrawals to arbitrary addresses and changes of the cold wallet list are confirmed with a 2FA code that `dv-signer` checks itself.
- `dv-updater` — automatic updates of `dv-merchant` and `dv-processing`. Managed from `dv-merchant`.

`dv-signer` can be installed on the same server as the other modules or on a separate one. On the same server it listens on `127.0.0.1` only. On a separate server only `dv-processing` connects to it, with mutually verified certificates (see [Installation](../installation/installation.md)).

## Additional packages

The ecosystem provides additional packages and tools that can be used to install and configure auxiliary services (PostgreSQL, Redis, etc.).
Their composition and installation methods may vary depending on the operating system and the specific application build.

## Application placement and user permissions

`dv-merchant`, `dv-processing` and `dv-updater` are installed in the `/home/dv` directory. A system user `dv:dv` is created for them automatically; it runs the services and owns the configuration files.

`dv-signer` runs as a separate system user `dv-signer` and is placed in system directories:

| Path | Purpose |
|---|---|
| `/usr/bin/dv-signer` | executable |
| `/etc/dv-signer/config.yaml` | configuration |
| `/etc/dv-signer/tls/` | server certificate and key |
| `/var/lib/dv-signer/db` | encrypted key vault |
| `/var/lib/dv-signer/backup` | encrypted backups |
| `/run/dv-signer/admin.sock` | socket for `dv-signer admin` commands; root and the `dv-signer-admin` group have access |

Services such as PostgreSQL and Redis are installed using standard operating system tools or automation tools supplied with the application.
They use regular system accounts and standard ports (unless otherwise specified in the configuration).
Service autostart is handled via `systemd`.
