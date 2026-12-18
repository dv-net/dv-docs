# Upgrade auf dv-signer

Ab Version 0.10 signiert `dv-processing` Transaktionen nur über `dv-signer` und startet ohne ihn nicht. Eine bestehende Installation wird mit demselben Skript aktualisiert wie bei der Installation:

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

Die Schritte und was nach dem Upgrade zu tun ist, sind unten beschrieben.

::: warning Aktualisieren Sie dv-processing nicht über yum/apt oder das Admin-Panel auf 0.10
`dv-processing` würde ohne `dv-signer` aktualisiert und nicht starten. Aktualisieren Sie nur mit dem Skript: es installiert zuerst `dv-signer`, erstellt eine Sicherung und aktualisiert erst danach `dv-processing`.

Das Skript ist nur für den Wechsel auf 0.10 nötig. Spätere Versionen von `dv-processing` und `dv-merchant` werden wie gewohnt über das Admin-Panel aktualisiert (siehe [Spätere Updates](#later-updates)).
:::

## Vor dem Upgrade

- Stellen Sie sicher, dass `dv-processing` auf diesem Server installiert ist: die Dateien `/home/dv/processing/dv-processing` und `/home/dv/processing/config.yaml` existieren. Ohne sie startet das Skript eine **neue Installation** statt eines Upgrades.
- Legen Sie einen sicheren Ort für das Master-Passwort von `dv-signer` fest. Es wird nirgends gespeichert und kann nicht wiederhergestellt werden.
- Solange die Schlüssel nach `dv-signer` übertragen werden, warten Auszahlungen. Wählen Sie eine Zeit mit geringer Last.

## Upgrade

Führen Sie auf dem `dv-processing`-Server aus:

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

Soll `dv-signer` auf einem separaten Server laufen, installieren Sie ihn zuerst dort (siehe [dv-signer auf einem separaten Server](./installation.md#separate-signer)) und führen Sie dann auf dem `dv-processing`-Server den ausgegebenen Befehl mit `DV_SIGNER_JOIN=<code>` aus.

Das Skript zeigt den Plan und fragt `Continue? [y/N]`. Vor Ihrer Antwort wird nichts geändert. Danach:

1. installiert es `dv-signer` und fragt nach einem neuen Master-Passwort. Bis `dv-signer` bereit ist, arbeitet `dv-processing` wie bisher;
2. stoppt es `dv-processing` und sichert Datenbank, Konfiguration und Binärdatei nach `/root/dv-upgrade-<datum>`;
3. aktualisiert es `dv-processing` und verbindet es mit `dv-signer`;
4. wartet es, bis die Schlüssel aller Eigentümer nach `dv-signer` übertragen sind. In `dv-processing` wird dabei nichts gelöscht;
5. aktualisiert es `dv-merchant` und `dv-updater`;
6. erstellt es eine Sicherung von `dv-signer`.

Die Konfigurationen von `dv-processing` und `dv-merchant` werden nicht überschrieben. Zu `/home/dv/processing/config.yaml` wird nur der Abschnitt `signer:` hinzugefügt.

Wenn etwas schiefgeht, beheben Sie die Ursache und führen Sie das Skript erneut aus: es macht dort weiter, wo es aufgehört hat.

## Nach dem Upgrade

Das Skript gibt diese Schritte am Ende aus. Sie werden auch in `/root/dv-upgrade-<datum>/README.txt` gespeichert.

### 1. Prüfen Sie den Merchant

Prüfen Sie im Admin-Panel, dass:

- die Guthaben und Wallets der Shops dieselben sind wie vor dem Upgrade;
- einem Kunden eine neue Wallet vergeben wird;
- eine Zahlung darauf gutgeschrieben wird;
- eine Auszahlung (Transfer) durchgeht.

Wenn Sie Auszahlungen vom Processing-Wallet vornehmen, aktivieren Sie sie in der Konfiguration von `dv-signer`: siehe [Auszahlungen vom Processing-Wallet](./installation.md#processing-payout).

### 2. Löschen Sie die Geheimnisse in dv-processing

Die Mnemonics, Passphrasen und 2FA-Geheimnisse der Eigentümer liegen jetzt in `dv-signer`, aber Kopien sind in der Datenbank von `dv-processing` geblieben. Löschen Sie sie. `dv-signer` muss laufen und entsperrt sein (`sudo dv-signer admin status`).

Zuerst die Prüfung. Sie ändert nichts; jeder Eigentümer muss `ok` sein:

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml'
```

Dann löschen:

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml --confirm'
```

::: danger Das Löschen kann nicht rückgängig gemacht werden
Danach liegen die Mnemonics nur noch in `dv-signer` und seinen Sicherungen, die sich nur mit dem Master-Passwort öffnen lassen. Stellen Sie vor dem Löschen sicher, dass eine Sicherung von `dv-signer` existiert (`/var/lib/dv-signer/backup`) und das Master-Passwort notiert ist.
:::

Eigentümer, die die Prüfung nicht bestehen, werden nicht gelöscht und bleiben unverändert.

### 3. Löschen Sie die Upgrade-Sicherung

`/root/dv-upgrade-<datum>` enthält die Mnemonics aller Eigentümer **im Klartext**. Wenn alles geprüft ist, löschen Sie sie:

```bash
sudo rm -rf /root/dv-upgrade-<datum>
```

Solange sie nicht gelöscht ist, sieht root bei jeder Anmeldung eine Erinnerung. Sobald alle Ordner `/root/dv-upgrade-*` gelöscht sind, entfernt sich die Erinnerung selbst.

## Spätere Updates {#later-updates}

Nach dem Wechsel auf 0.10 werden `dv-processing` und `dv-merchant` wie bisher über das Admin-Panel aktualisiert. Die Verbindung zu `dv-signer` bleibt beim Update erhalten.

`dv-signer` wird nicht über das Admin-Panel aktualisiert. Aktualisieren Sie ihn mit dem Paketmanager auf dem `dv-signer`-Server:

```bash
sudo yum install dv-signer      # CentOS / RHEL
sudo apt install dv-signer      # Debian / Ubuntu
```

Das Update startet `dv-signer` neu und sperrt den Tresor. Entsperren Sie ihn direkt nach dem Update, sonst warten Auszahlungen:

```bash
sudo dv-signer admin unlock
```
