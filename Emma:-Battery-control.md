
> **Hinweis: Diese Seite wurde zusammengeführt**
>
> Der Inhalt dieser Seite ist jetzt Teil von
> [Battery control](https://github.com/bolliy/ioBroker.sun2000/wiki/Battery-control)
> (Abschnitt "Batteriesteuerung über Emma").
>
> Bitte die Lesezeichen/Links entsprechend aktualisieren — diese Seite wird
> nicht mehr weitergepflegt.
>
> _Zusammengeführt am 26.07.2026._

## Batteriesteuerung über Emma

> Hinweis: Dieser Abschnitt gilt für Anlagen mit einer **Emma** statt eines
> SDongle. Der Einstiegspunkt für die Sollwerte ist hier
> `sun2000.0.emma.control.battery` statt `sun2000.0.inverter.x.control.battery`.
>
> Hintergrund zu den Zusammenhängen in FusionSolar:
> <https://support.huawei.com/enterprise/de/doc/EDOC1100312274/10ccd671/battery-control>
> und <https://support.huawei.com/enterprise/de/doc/EDOC1100338827/91f05cd6>

### Voraussetzung: Laden von der AC-Seite aktivieren

Damit die Batterie überhaupt aus dem öffentlichen Netz geladen werden kann,
muss zunächst in der Huawei-App **"Von AC-Seite laden"** aktiviert werden — dafür
gibt es aktuell (noch) kein eigenes Modbus-Register. Eine Anleitung dazu findet
sich hier: <https://pvvis.de/know-how-huawei-ac-laden/>

Ist das erledigt, steht für das Laden bzw. Entladen aus bzw. in das Netz über die Emma der **TOU-Modus
(Time of Use)** zur Verfügung.

### TOU aktivieren (Adapterkonfiguration)

In der Adapterkonfiguration unter dem Reiter **"Energy Control"** die Option
`Create default TOU settings` aktivieren, speichern und den Adapter neu starten.
Im Log sollte anschließend u. a. erscheinen:

`emma control: The default TOU setting are transferred`
`emma control: service queue initialized`

> Die individuellen Lade-/Entlade-Zeitfenster des TOU-Modus lassen sich
> darüber hinaus feingranular über
> `sun2000.0.emma.control.battery.tou.chargeDischargeTimeWindows` konfigurieren
> — siehe [Time of Use control (TOU)](https://github.com/bolliy/ioBroker.sun2000/wiki/Time-of-Use-control-(TOU)).

### Laden über TOU starten

`sun2000.0.emma.control.battery.ESSControlMode` : 5 (TOU – Time of Use)

`sun2000.0.emma.control.battery.tou.maximumPowerForChargingFromGrid` : 1 (Ladeleistung aus dem Netz in kW, hier 1 kW)

Nach ca. 1–2 Minuten sollte der Speicher aus dem Netz geladen werden.

### Laden über TOU wieder beenden

`sun2000.0.emma.control.battery.ESSControlMode` : 2 (maximaler Eigenverbrauch)

---
## Verarbeitung der Sollwerte durch den Adapter

https://github.com/bolliy/ioBroker.sun2000/wiki/Verarbeitung-der-Sollwerte

