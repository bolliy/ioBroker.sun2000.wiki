> [!WARNING]
> Older SDongle will eventually freeze and become offline. In this case firmware **V200R022C10SPC126** is recommended for the sDongle.

> [!NOTE]
> Download the sDongle firmware https://support.huawei.com/enterprise/en/fusionsolar/sdongle-pid-23826585/software

# Fehlerprotokollierung und Fehlerbehebung (Troubleshooting)

Der Adapter überwacht die Modbus-Kommunikation selbstständig (Watchdog) und meldet Probleme an zwei Stellen:

1. im **Adapterlog** ([Anleitung zum Adapterlog](https://www.youtube.com/watch?v=-1PCHancttc)) und
2. im Datenpunkt **`sun2000.x.info.JSONhealth`**.

## Warnungen im Adapterlog

Der Watchdog wertet den Zustand alle zwei Minuten aus. Damit das Log nicht mit gleichlautenden Meldungen überflutet wird, gilt seit der Version 2.7.4:

* Eine Warnung wird **nur bei einer Änderung** ausgegeben, also wenn ein Problem neu auftritt.
* Besteht das Problem weiter, wird die Warnung höchstens **alle 30 Minuten** wiederholt.
* Ist das Problem behoben, erscheint eine **Info-Meldung** (z. B. „Error rate of the Modbus communication is back to normal.“).
* Die Fehlerrate wird erst nach **zwei aufeinanderfolgenden Auswertungsfenstern** (ca. 4 Minuten) über dem Schwellwert gemeldet. Kurze Aussetzer lösen also keine Warnung aus.

Folgende Meldungen sind möglich:

| Meldung (sinngemäß) | Bedeutung | Was tun? |
|---|---|---|
| `Can't read data from device! Please check the adapter configuration.` | Es konnten überhaupt keine Daten gelesen werden (`errno` 101). | IP-Adresse, Port und Modbus-IDs in der Adapterkonfiguration prüfen. Modbus TCP muss am Gerät freigeschaltet sein. |
| `Please increase the polling interval in the adapter settings so that all data is read.` | Daten werden gelesen, aber nicht alle Register im eingestellten Intervall (`errno` 102). | Abfrageintervall in den Adaptereinstellungen erhöhen. Typisch für veraltete sDongle. | |
| `No device is reachable.` | Es ist kein Gerät mehr erreichbar. (`errno` 103). | Netzwerk prüfen |
| `Too many errors occurred during Modbus communication.` | Die Fehlerrate liegt über 2 % (`errno` 3). | Firmwarestände aller Geräteeinheiten prüfen, internen Modbus-Proxy nutzen bei konkurrierender modbus Zugriffe. Auch falsch konfigurierte Modbus-IDs können die Ursache sein. |
| `Error rate of the Modbus communication is back to normal.` | Die Fehlerrate ist wieder unter dem Schwellwert. | Keine Aktion nötig. |

> [!NOTE]
> Wenn ein Wechselrichter nicht mehr erreichbar ist (z. B. im Standby), werden die Meldungen dieses Geräts zur Entlastung des Logs nur noch im Log-Level *debug* ausgegeben. Der Adapter weist darauf mit einer Info-Meldung hin und meldet sich wieder, sobald das Gerät erreichbar ist.

## Datenpunkt `sun2000.x.info.JSONhealth`

In diesem Datenpunkt wird alle 2 Minuten ein JSON („JavaScript Object Notation“) mit Informationen zum Zustand des Adapters gespeichert. Solange keine Verbindung zum Gerät besteht, wird er bei jedem Watchdog-Zyklus aktualisiert.

```json
{
  "message": "No problems detected",
  "modbus": {
    "timeout": 10000,
    "delay": 0,
    "connectDelay": 5000,
    "stat": {
      "successSumCounter": 84395,
      "errorSumCounter": 850,
      "errorRate": 0.01,
      "ETIMEDOUT": 115
    },
    "currentStat": {
      "success": 118,
      "errors": 4,
      "timeouts": 3,
      "total": 122,
      "errorRate": 0.033,
      "timeoutRate": 0.025
    }
  }
}
```

### `modbus.stat` – Summen seit dem Adapterstart

| Eigenschaft | Bedeutung |
|---|---|
| `successSumCounter` | Anzahl der erfolgreichen Modbus-Abfragen seit dem Start des Adapters |
| `errorSumCounter` | Anzahl der Abfragen, die mit einem Fehler quittiert wurden |
| `errorRate` | Fehleranteil als Dezimalzahl (0.033 = 3,5 %) |
| `ETIMEDOUT` | Anzahl der Abfragen, die in ein Timeout gelaufen sind |

Die Summen verwässern bei langer Laufzeit akute Probleme: Nach mehreren Tagen fällt ein plötzlicher Anstieg der Fehler kaum noch ins Gewicht.

### `modbus.currentStat` – aktuelles Auswertungsfenster

`currentStat` enthält nur die Abfragen **seit der letzten Auswertung** (ca. 2 Minuten) und zeigt damit den aktuellen Zustand der Verbindung. Auf dieser Statistik beruhen auch die Warnungen im Log.

| Eigenschaft | Bedeutung |
|---|---|
| `success` | erfolgreiche Abfragen im Fenster |
| `errors` | fehlerhafte Abfragen im Fenster |
| `timeouts` | davon Timeouts (`ETIMEDOUT`) |
| `total` | Summe aus `success` und `errors` |
| `errorRate` | Anteil der Fehler an `total` als Dezimalzahl (0.02 = 2 %) |
| `timeoutRate` | Anteil der Timeouts an `total` als Dezimalzahl |

Eine Fehlerrate wird erst bewertet, wenn im Fenster mindestens 20 Abfragen stattgefunden haben (z. B. nicht nachts im Standby).

### `errno` – Fehlercodes

| `errno` | Bedeutung |
|---|---|
| *(nicht vorhanden)* | Keine Probleme erkannt |
| `1` | Keine Verbindung zum Gerät. |
| `2` | Interner Intervalfehler (Adapter wird neu gestartet) – erkennbar an der Eigenschaft `message`. |
| `3` | Fehlerrate der Modbus-Kommunikation zu hoch. |
| `101` | Es können keine Daten vom Gerät gelesen werden. Adapterkonfiguration prüfen. |
| `102` | Es werden Daten gelesen, aber nicht alle Register im eingestellten Intervall. |
| `103` | Kein Gerät ist mehr erreichbar. Netzwerk prüfen. |


Bei `101` und `102` enthält das JSON zusätzlich Angaben zum betroffenen Register (`address`, `modbusID`).

## Fehlerbehebung bei hoher Fehlerrate

Der Adapter meldet sich bei hoher Fehlerrate automatisch. Du kannst aber auch selbst in `JSONhealth` nachsehen: Liegt der Anteil von `errorRate` > 2%, beachte Folgendes. Beurteile den aktuellen Zustand am besten anhand von **`currentStat`**.

1. Überprüfe, ob auf allen Geräteeinheiten außer auf dem Smart Dongle (siehe Pkt. 4) die aktuelle Firmware läuft. Ansonsten kann es zu Funktionsstörungen zwischen den Geräteeinheiten kommen.
Updateanleitung: https://photomate.zendesk.com/hc/en-gb/articles/5284293701149-Upgrade-firmware-of-SUN2000-Inverter-via-fusionsolar-app

2. Die Huawei modbus Implementierung ist leider nicht multi-client-fähig. Es können also nicht mehrere modbus-clients gleichzeitig auf die modbus-Schnittstelle zugreifen.
Deshalb bitte hierfür den modbus proxy des Adapters verwenden.
Siehe: https://github.com/bolliy/ioBroker.sun2000/wiki/Modbus-Proxy

3. Sofern man über FusionSolar die „Echtzeitdaten“-Aktualisierung einschaltet oder die Batteriekonfiguration aufruft, wird der SDongle aufgefordert seine Daten dauerhaft zu aktualisieren. Dieses kann zu Timeout-Fehlermeldung im Adapter führen.

4. Sofern ein älterer sDongle eingesetzt wird, ist folgendes zu beachten. sDongle Hardware mit der **STM32F427 CPU** können nur ohne Timeout-Fehler mit einer Firmware bis Version **V200R022C10SPC126** betrieben werden. Zur Zeit ist nur eine frühere Version V200R022C10SPC114 auf dem Huawei Portal https://support.huawei.com/enterprise/en/fusionsolar/sdongle-pid-23826585/software verfügbar. In diesem Fall ist ein [Downgrade](https://wattkraft-de.zendesk.com/hc/de-de/articles/18525839524114-Update-SDongle) des SDongle Firmware notwendig.
Weitere interessante Hintergrundinformationen zum Thema sDongle findet ihr hier im evcc Forum: https://github.com/evcc-io/evcc/discussions/22534

5. Für eine fehlerfreie Modbus-Kommunikation über den Smart Dongle sollte zwingend ein LAN-Kabel (TP-Kabel) verwendet werden. Der Huawei sDongle besitzt nur eine sehr kleine, interne WLAN-Antenne. Da Wechselrichter meist in Umgebungen mit viel Beton, dicken Wänden oder im Außenbereich montiert sind, ist das Signalstärke zu gering. Die Verbindung über WLAN ist in der Praxis häufig die Ursache für Verbindungsabbrüche, Timeouts (Fehlercode ETIMEDOUT) und unvollständige Datenreihen bei Huawei SUN2000 Wechselrichtern.

Ansonsten ist anzumerken, dass Timeout-Fehlermeldungen gerade im Winter beim vermehrten Umschalten des Betriebsstatus `sun2000.x.inverter.x.deviceStatus` zu erwarten sind.
