---
title: "ZFS-Pools mit systemd überwachen und per Mail alarmieren"
date: 2026-11-27T21:34:00+01:00
draft: false
tags:
  - Linux
  - ZFS
  - systemd
  - Proxmox
  - Monitoring
---

Dieser Artikel beschreibt eine Lösung, um ZFS-Pools auf einem Proxmox-Server zu überwachen. Sie ersetzt kein professionelles Monitoring, zum Beispiel per SNMP, sondern dient als zusätzliche Absicherung bei kritischen Ereignissen.

Als Beispiel dient mein Homelab. Ich möchte eine Benachrichtigung erhalten, wenn eine Festplatte ausfällt. Dafür prüft das Skript regelmäßig den Zustand der ZFS-Pools und verschickt bei Problemen eine E-Mail über SMTP. Wenn bereits ein Mail-Relay zur Verfügung steht, ist die Lösung in etwa fünf Minuten eingerichtet.

Wichtig: Hardware und Erreichbarkeit des Servers sollten weiterhin extern überwacht werden. Fällt der Server aus oder kann er keine E-Mails mehr versenden (das prüft unser Skript nicht!), funktioniert auch diese Benachrichtigung nicht. Versteht die Lösung daher als zusätzlichen Alarmweg und testet, ob die Meldungen tatsächlich ankommen.

**Update:** Diese Anleitung zeigt eine einfache, polling-basierte Lösung mit einem Skript und einem systemd-Timer. ZFS bringt mit dem [ZFS Event Daemon (ZED)](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Operations/Troubleshooting.html) mittlerweile aber auch ein ereignisbasiertes Werkzeug mit, das ZFS-Ereignisse verarbeitet und über passende Erweiterungen Benachrichtigungen auslösen kann. Ein Freund, der diesen Artikel heute gelesen hat, hat mich darauf hingewiesen, dass ZED beziehungsweise `zpool events` eine Alternative zum regelmäßigen Abfragen per Skript sein können. Das kann weniger eigene Konfiguration bedeuten. Für dieses Beispiel bleibe ich jedoch bei meinem Skript. Vielen Dank an [Sergeant Biggs](https://blog.sergeantbiggs.net) für den Hinweis!

## Das Prüfskript

Zuerst legen wir das Skript `/usr/local/sbin/zfs_pool_check.sh` an:

```bash
nano /usr/local/sbin/zfs_pool_check.sh
```
Dort kommt folgender Inhalt hinein. mail@some.example ersetzt ihr durch die Adresse, an die die Meldungen gehen sollen:

```bash
#!/bin/bash
set -uo pipefail

EMAIL_ADDRESS="mail@some.example"
HOST="$(hostname -f 2>/dev/null || hostname)"

pools=$(zpool list -H -o name 2>/dev/null) || {
    echo "zpool list failed on $HOST" \
        | mail -s "ZFS Alert: zpool list failed ($HOST)" "$EMAIL_ADDRESS"
    exit 1
}

if [ -z "$pools" ]; then
    echo "No ZFS pools found on $HOST" \
        | mail -s "ZFS Alert: No pools found ($HOST)" "$EMAIL_ADDRESS"
    exit 1
fi

rc=0

for pool in $pools; do
    health=$(zpool list -H -o health "$pool" 2>/dev/null) || {
        echo "Could not read the status of pool $pool on $HOST" \
            | mail -s "ZFS Alert: Could not read pool status ($HOST)" "$EMAIL_ADDRESS"
        rc=1
        continue
    }

    case "$health" in
        ONLINE)
            ;;
        *)
            printf 'ZFS Pool %s is %s on %s\n\n%s\n' \
                "$pool" "$health" "$HOST" "$(zpool status -x "$pool")" \
                | mail -s "ZFS Alert: Pool $pool $health ($HOST)" "$EMAIL_ADDRESS"
            rc=1
            ;;
    esac
done

exit "$rc"
```

Danach machen wir das Skript ausführbar:

```bash
chmod 755 /usr/local/sbin/zfs_pool_check.sh
```

## Postfix und Mail-Befehl installieren

Für den Versand verwenden wir hier Postfix als SMTP-Relay und `bsd-mailx` für den `mail`-Befehl. Alternativ wäre ein schlankerer SMTP-Client wie msmtp eine mögliche Alternative: 

```bash
apt update
apt install -y bsd-mailx postfix ca-certificates
```

## SMTP-Relay konfigurieren

Die folgenden Werte sind Platzhalter. Ersetzt sie durch die Angaben eures SMTP-Anbieters:

```bash
postconf -e 'relayhost = [SMTP_SERVER]:PORT'
postconf -e 'smtp_sasl_auth_enable = yes'
postconf -e 'smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd'
postconf -e 'smtp_sasl_security_options = noanonymous'
postconf -e 'smtp_tls_security_level = encrypt'
postconf -e 'smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt'
```

`smtp_tls_security_level = encrypt` sorgt dafür, dass Postfix die Verbindung zum SMTP-Relay nur verschlüsselt aufbaut.

## SMTP-Zugangsdaten hinterlegen

Falls euer SMTP-Relay eine Anmeldung verlangt, kommen die Zugangsdaten in `/etc/postfix/sasl_passwd`. Ersetzt Server, Benutzername und Passwort durch eure SMTP-Daten:

```bash
nano /etc/postfix/sasl_passwd
```

Tragt dort folgende Zeile ein:

```text
[SMTP_SERVER]:587 SMTP_BENUTZERNAME:SMTP_PASSWORT
```

Anschließend schützen wir die Datei, sodass nur root sie lesen kann, und wandeln sie in das von Postfix verwendete Format um:

```bash
chmod 600 /etc/postfix/sasl_passwd
postmap /etc/postfix/sasl_passwd
```

Die Datei enthält ein Passwort und sollte deshalb nur für root lesbar sein. Beachtet auch, dass ein Passwort, das direkt in einen Befehl geschrieben wird, je nach Shell-Konfiguration in der History landen kann.

## Absenderadresse setzen

Manche SMTP-Anbieter erlauben nur bestimmte Absenderadressen. Wenn euer Relay eine feste Absenderadresse verlangt, könnt ihr ausgehende Absender mit einer Canonical-Map umschreiben.

Dazu legen wir die Datei `/etc/postfix/sender_canonical_maps` an:

```text
/.+/ mail@some.example
```

Danach konfigurieren wir Postfix entsprechend:

```bash
postconf -e 'sender_canonical_maps = regexp:/etc/postfix/sender_canonical_maps'
postconf -e 'sender_canonical_classes = envelope_sender, header_sender'
```

Wenn euer SMTP-Anbieter keinen bestimmten Absender verlangt, könnt ihr diesen Schritt weglassen.

## Postfix neu laden und den Versand testen

Nach den Änderungen laden wir Postfix neu:

```bash
systemctl reload postfix
```

Dann schicken wir eine Test-Mail an die gewünschte Empfängeradresse:

```bash
echo "Testmail vom ZFS-Monitoring" | mail -s "Postfix-Test" mail@some.example
```

Die letzten Postfix-Meldungen lassen sich im Journal kontrollieren:

```bash
journalctl -u postfix --since "5 min ago" --no-pager
```

Achtet auf `status=sent`. Bei `Connection timed out` kann der Server den SMTP-Port – hier Port 587 – möglicherweise nicht erreichen.

## systemd-Service und Timer einrichten

Damit das Skript regelmäßig läuft, bekommt es eine eigene Service-Unit. Die Datei `/etc/systemd/system/zfs_pool_check.service` enthält:

```ini
[Unit]
Description=ZFS pool health check
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/zfs_pool_check.sh
```

Der Service führt das Skript einmal aus und beendet sich danach wieder. Der Timer startet diesen Service alle 20 Minuten.

Dafür legen wir `/etc/systemd/system/zfs_pool_check.timer` an:

```ini
[Unit]
Description=Run ZFS pool check every 20 minutes

[Timer]
OnCalendar=*:0/20
RandomizedDelaySec=5m
Persistent=true

[Install]
WantedBy=timers.target
```

`RandomizedDelaySec=5m` verteilt den Startzeitpunkt um bis zu fünf Minuten. Mit `Persistent=true` wird eine verpasste Ausführung nachgeholt, wenn der Timer während der geplanten Zeit nicht aktiv war.

Jetzt lassen wir systemd die neuen Units einlesen und aktivieren den Timer:

```bash
systemctl daemon-reload
systemctl enable --now zfs_pool_check.timer
```

## Kontrolle

Ob der Timer aktiv ist und wann er das nächste Mal läuft, sehen wir mit:

```bash
systemctl list-timers zfs_pool_check.timer
```

Den Service können wir manuell starten:

```bash
systemctl start zfs_pool_check.service
```

Die Ausgabe der letzten Ausführung prüfen wir im Journal:

```bash
journalctl -u zfs_pool_check.service -n 20 --no-pager
```

## Alarm testen

Für den eigentlichen Alarmtest reicht es normalerweise, eine Test-Mail zu verschicken. Einen Pool absichtlich mit `zpool offline` zu degradieren, würde ich nicht auf einem produktiven System machen. Das kann die Verfügbarkeit des Pools beeinträchtigen. Wenn ihr den Alarmweg trotzdem vollständig testen wollt, macht das nur in einer Testumgebung oder mit einem leeren Pool, bei dem der Ausfall einzelner Geräte ausdrücklich unkritisch ist.

Zuerst lassen wir uns die Pools anzeigen:

```bash
zpool list
```

Anschließend zeigen wir die Geräte und vollständigen Gerätepfade eines Pools an. Ersetzt `POOLNAME` durch den Namen des gewünschten Pools:

```bash
zpool status -P POOLNAME
```

Ersetzt in den folgenden Befehlen `POOLNAME` durch den Poolnamen und `DEVICE` durch den Gerätenamen oder Gerätepfad aus der Ausgabe von `zpool status -P`.

1. Gerät vorübergehend offline nehmen:

   ```bash
   zpool offline POOLNAME DEVICE
   ```

2. Poolstatus prüfen:

   ```bash
   zpool status POOLNAME
   ```

   Prüft, ob der Pool den erwarteten Status `DEGRADED` anzeigt.

3. Prüfskript manuell ausführen:

   ```bash
   systemctl start zfs_pool_check.service
   ```

4. Postfix-Log auf den Mailversand prüfen:

   ```bash
   journalctl -u postfix --since "5 min ago" --no-pager
   ```

Nach dem Test müsst ihr das Gerät wieder online nehmen. Prüft anschließend den Poolstatus:

```bash
zpool online POOLNAME DEVICE
zpool status POOLNAME
```




