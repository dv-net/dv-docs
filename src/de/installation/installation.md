# Installation

Das Skript installiert PostgreSQL, Redis, `dv-signer`, `dv-processing`, `dv-merchant` und `dv-updater`.

Ist `dv-processing` auf dem Server bereits installiert, installiert das Skript es nicht neu, sondern aktualisiert es: siehe [Upgrade auf dv-signer](./upgrade.md).

## Installation auf einem Server

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

`dv-signer` speichert die Schlüssel der Eigentümer und signiert Transaktionen. Auf demselben Server wie `dv-processing` lauscht er nur auf `127.0.0.1` und ist von außen nicht erreichbar.

Während der Installation fragt das Skript nach einem neuen **Master-Passwort für `dv-signer`** (mindestens 12 Zeichen). Damit werden alle Schlüssel der Eigentümer verschlüsselt.

::: danger Das Master-Passwort wird nirgends gespeichert und kann nicht wiederhergestellt werden
Bewahren Sie es sicher auf. Ohne es lassen sich die Schlüssel in `dv-signer` und in seinen Sicherungen nicht öffnen.
:::

Ist eine Firewall aktiv, öffnen Sie die Ports 80 und 443.

## dv-signer auf einem separaten Server {#separate-signer}

Die Schlüssel können auf einem separaten Server liegen, mit dem sich nur `dv-processing` verbindet.

1. Führen Sie auf dem Server für `dv-signer` den folgenden Befehl aus. `dv-processing` verbindet sich über die erste IP des Servers mit ihm. Für eine andere Adresse (zum Beispiel einen DNS-Namen) fügen Sie vor `bash -c` die Variable `DV_SIGNER_HOST=<host>` hinzu.

   ```bash
   sudo DV_SIGNER_ONLY=1 bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

   Das Skript installiert `dv-signer`, fragt nach dem Master-Passwort und gibt den Befehl für den zweiten Server mit einem einmaligen Verbindungscode (`dvs1-…`) aus. Der Code ist 2 Stunden gültig.

2. Führen Sie auf dem Server für `dv-processing` und `dv-merchant` den ausgegebenen Befehl aus:

   ```bash
   sudo DV_SIGNER_JOIN=<code> bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

Der Code enthält die Adresse von `dv-signer`, den Fingerabdruck seines Zertifikats und ein einmaliges Geheimnis. Zwischen den Servern werden keine Schlüssel oder Zertifikate kopiert.

Öffnen Sie den Port von `dv-signer` (standardmäßig 9443) in der Firewall **nur für den `dv-processing`-Server**. Der Port wird mit `DV_SIGNER_PORT` festgelegt.

Ist der Code abgelaufen, erstellen Sie auf dem `dv-signer`-Server einen neuen:

```bash
sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
```

## dv-processing manuell mit dv-signer verbinden {#manual-join}

Ab Version 0.10 startet `dv-processing` nicht ohne `dv-signer`. Die Pakete `dv-processing` und `dv-merchant` können früher installiert werden, aber `dv-processing` arbeitet erst, wenn es mit einem installierten und entsperrten `dv-signer` verbunden ist. `dv-merchant` vergibt Wallets und führt Auszahlungen über `dv-processing` aus und arbeitet daher ebenfalls erst danach.

Normalerweise verbindet das Skript `dv-processing` selbst. Manuell verbinden müssen Sie, wenn das Skript mit dieser Meldung endet:

```
Installation completed, but dv-processing is not connected to dv-signer yet
```

Das passiert zum Beispiel, wenn das Skript ohne Terminal läuft und nicht nach dem Master-Passwort fragen kann, oder wenn der Verbindungscode abgelaufen ist.

1. Bereiten Sie `dv-signer` vor. Auf einem neuen Server legen Sie den Tresor an (es wird nach dem Master-Passwort gefragt), auf einem bestehenden entsperren Sie ihn:

   ```bash
   sudo dv-signer admin init      # neuer Tresor
   sudo dv-signer admin unlock    # bestehender Tresor
   ```

2. Erstellen Sie auf dem `dv-signer`-Server einen Verbindungscode. Geben Sie in `--addr` die Adresse an, über die sich `dv-processing` verbindet:

   ```bash
   # dv-signer auf demselben Server
   sudo dv-signer admin join-token --addr 127.0.0.1:9443 --replace

   # dv-signer auf einem separaten Server
   sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
   ```

   Der Befehl gibt einen einmaligen Code `dvs1-…` aus.

3. Verbinden Sie `dv-processing` auf seinem Server und starten Sie es neu:

   ```bash
   cd /home/dv/processing && sudo ./dv-processing signer join -c config.yaml <code>
   sudo chown -R dv:dv /home/dv/processing/signer
   sudo systemctl restart dv-processing
   ```

`signer join` prüft `dv-signer` anhand des Zertifikat-Fingerabdrucks im Code, registriert `dv-processing` darin und fügt den Abschnitt `signer:` zu `config.yaml` hinzu. Der Rest der Konfiguration bleibt unverändert.

## Nach der Installation

Öffnen Sie im Browser `http://<Server-IP>` oder eine mit dieser IP verknüpfte Domain und schließen Sie die Einrichtung ab. Wie Sie eine Domain verknüpfen: [Domain-Verknüpfung](./domain-linking.md).

## dv-signer nach einem Neustart entsperren

Nach jedem Neustart von `dv-signer` oder des Servers ist der Schlüsseltresor gesperrt. Solange er gesperrt ist, kann `dv-processing` keine Transaktionen signieren und Auszahlungen warten. Entsperren Sie ihn mit dem Master-Passwort:

```bash
sudo dv-signer admin unlock
```

Zustand des Tresors:

```bash
sudo dv-signer admin status
```

## Sicherungen von dv-signer

```bash
sudo dv-signer admin backup
```

Die Sicherung ist mit dem Master-Passwort verschlüsselt und wird in `/var/lib/dv-signer/backup` gespeichert. Kopieren Sie die Sicherungen regelmäßig auf einen anderen Server oder Datenträger.

## Auszahlungen vom Processing-Wallet {#processing-payout}

Standardmäßig signiert `dv-signer` keine Überweisungen vom Processing-Wallet an beliebige Adressen: solche Auszahlungen lassen sich nicht mit einem 2FA-Code bestätigen und werden daher abgelehnt. Wenn Sie Auszahlungen vom Processing-Wallet vornehmen, erlauben Sie sie in der Konfiguration von `dv-signer` auf dessen Server.

::: warning Auszahlungen ohne 2FA-Code
Mit dieser Einstellung signiert `dv-signer` jede Überweisung vom Processing-Wallet ohne 2FA-Code. Wird der `dv-processing`-Server kompromittiert, kann ein Angreifer alles vom Processing-Wallet abziehen. Hot- und Cold-Wallets sind davon nicht betroffen. Halten Sie auf dem Processing-Wallet nur den Betrag, der für Auszahlungen nötig ist.
:::

Fügen Sie in `/etc/dv-signer/config.yaml` den Abschnitt `policy` hinzu, prüfen Sie die Konfiguration und starten Sie `dv-signer` neu. Nach dem Neustart ist der Tresor gesperrt, entsperren Sie ihn:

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

Dieselbe Einstellung erlaubt auch, externe Tron-Adressen vom Processing-Wallet zu aktivieren. Eigene Wallets werden auch ohne sie aktiviert.

## Parameter des Skripts

Die Parameter werden als Umgebungsvariablen vor `bash -c` angegeben:

| Variable | Bedeutung |
|---|---|
| `DV_SIGNER_ONLY=1` | nur `dv-signer` installieren |
| `DV_SIGNER_HOST=<host>` | DNS-Name oder IP des `dv-signer`-Servers, zusammen mit `DV_SIGNER_ONLY` |
| `DV_SIGNER_PORT=<port>` | Port von `dv-signer`, standardmäßig 9443 |
| `DV_SIGNER_JOIN=<code>` | mit `dv-signer` auf einem anderen Server verbinden |
| `DV_UPGRADE=1` | ohne Bestätigungsfrage aktualisieren |

Ohne Terminal (zum Beispiel aus einem Automatisierungssystem) kann das Skript nicht nach dem Master-Passwort fragen. Der Tresor bleibt dann uninitialisiert, und das Skript gibt die Befehle aus, die manuell auszuführen sind.
