# Anwendungsmodule

## Hauptmodule

Die Anwendung besteht aus vier Modulen:

- `dv-merchant` — der Webserver, das Zahlungsformular und das Admin-Panel, die Anbindung an Börsen und die gesamte Geschäftslogik: Projekte, Kunden-Wallets, Webhooks an den Shop, Regeln für die Weiterleitung der erhaltenen Kryptowährung.
- `dv-processing` — die Arbeit mit den Blockchains: erstellt Wallet-Adressen, verfolgt eingehende Zahlungen, erstellt und sendet Transaktionen im Auftrag von `dv-merchant`. Ab Version 0.10 speichert es keine Schlüssel: jede Transaktion wird über `dv-signer` signiert.
- `dv-signer` — der Schlüsseltresor. Speichert die Mnemonics der Eigentümer verschlüsselt und signiert Transaktionen auf Anfrage von `dv-processing`. Die Schlüssel sind mit einem Master-Passwort verschlüsselt, das nirgends gespeichert wird: nach jedem Neustart muss der Tresor entsperrt werden (`sudo dv-signer admin unlock`). Auszahlungen an beliebige Adressen und Änderungen der Liste der Cold-Wallets werden mit einem 2FA-Code bestätigt, den `dv-signer` selbst prüft.
- `dv-updater` — automatische Aktualisierung von `dv-merchant` und `dv-processing`. Wird von `dv-merchant` gesteuert.

`dv-signer` kann auf demselben Server wie die anderen Module oder auf einem separaten Server installiert werden. Auf demselben Server lauscht er nur auf `127.0.0.1`. Auf einem separaten Server verbindet sich nur `dv-processing` mit ihm, über gegenseitig geprüfte Zertifikate (siehe [Installation](../installation/installation.md)).

## Zusätzliche Pakete

Das Ökosystem bietet zusätzliche Pakete und Werkzeuge, mit denen Hilfsdienste (PostgreSQL, Redis usw.) installiert und konfiguriert werden können. Ihr Umfang und die Installationsmethoden können je nach Betriebssystem und konkretem Build der Anwendung variieren.

## Ablage der Anwendungen und Benutzerrechte

`dv-merchant`, `dv-processing` und `dv-updater` werden im Verzeichnis `/home/dv` installiert. Für sie wird automatisch der Systembenutzer `dv:dv` angelegt, unter dem die Dienste laufen und dem die Konfigurationsdateien gehören.

`dv-signer` läuft unter einem eigenen Systembenutzer `dv-signer` und liegt in Systemverzeichnissen:

| Pfad | Zweck |
|---|---|
| `/usr/bin/dv-signer` | ausführbare Datei |
| `/etc/dv-signer/config.yaml` | Konfiguration |
| `/etc/dv-signer/tls/` | Zertifikat und Schlüssel des Servers |
| `/var/lib/dv-signer/db` | verschlüsselter Schlüsseltresor |
| `/var/lib/dv-signer/backup` | verschlüsselte Sicherungen |
| `/run/dv-signer/admin.sock` | Socket für die Befehle `dv-signer admin`; Zugriff haben root und die Gruppe `dv-signer-admin` |

Dienste wie PostgreSQL und Redis werden mit den Standardmitteln des Betriebssystems oder mit den mitgelieferten Automatisierungswerkzeugen installiert. Sie verwenden normale Systemkonten und Standardports (sofern in der Konfiguration kein anderer Port angegeben ist).
Der automatische Start der Dienste erfolgt über `systemd`.
