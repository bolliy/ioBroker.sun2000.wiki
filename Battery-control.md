> [!NOTE]
> This description is only valid when using an **SDongle**
>
## Batteriesteuerung über Emma

## Beispiel Szenarien
Ich möchte anhand einiger Beispiele die Möglichkeiten aufzeigen.

Über den Pfad `sun2000.0.inverter.x.control.battery` gelangt man zu den Einstellwerten (Sollwerte). Das `x` steht für den index des Wechselrichtes (0..4).

Alle hier vorgestellten Einstellungen können nur ausgeführt werden, sofern sich das Speichersystem im RUNNING Mode befindet. Ansonsten muss der [Speicher aufgeweckt](https://github.com/bolliy/ioBroker.sun2000/wiki/Speichersystem-aufwecken-(wake-up-Luna)) werden.  

## Laden des Speichers ac-seitig
Überschüssige Energie aus einem ac-seitig angeschlossenen Stromerzeugers (z.B. eine zusätzliche kleine PV-Anlage ohne Speicher) soll in der LUNA2000 gespeichert werden.

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : true

`sun2000.0.inverter.x.control.battery.workingModeSettings` : 2 (Maximise self consumption)

## Laden des Speichers über dynamische Stromtarife
Durch das Laden des Hausspeichers oder des Elektroautos in Zeiten niedriger Strompreise (zum Beispiel nachts, wenn die Nachfrage gering ist) kann der Nutzer Geld sparen. 

Zuerst muss über den Konfigurationstab "**Battery control**" die Checkbox `Create default TOU settings` aktiviert werden. Sofern der "workingModeSettings" auf "2" eingestellt ist, wird ein einfacher TOU (Time of use) Zeitplan erstellt und zu den Wechselrichtern mit angeschlossenem Speicher übertragen. Der Zeitplan sieht vor, dass zu jeder Zeit Energie aus dem öffentlichen Netz geladen wird. Aktiviert wird dieser TOU-Zeitplan erst durch den "workingModeSettings" : "5". 
> [!NOTE]
> Alternativ kann ab der Version 2.6.0 die Erfassung der Time of Use (TOU)-Funktion genutzt werden. Damit lassen sich feste Zeitfenster definieren, in denen der Akku entweder geladen oder entladen werden soll.
>
>https://github.com/bolliy/ioBroker.sun2000/wiki/Time-of-Use-control-(TOU)

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : true

`sun2000.0.inverter.x.control.battery.workingModeSettings` : 5 (TOU)

Zusätzlich können die Ladeleistung aus dem Netz und die Ladekapazitätzgrenze eingestellt werden.

`sun2000.0.inverter.x.control.battery.powerOfChargeFromGrid` : 2500 (Ladeleistung aus dem Netz mit 2,5kW)

`sun2000.0.inverter.x.control.battery.gridChargeCutoffSOC` : 50 (Ladung aus dem Netz wird bei SOC 50% beendet)

Soll der Ladevorgang aus dem Netz wieder beendet werden, müssen folgende Befehle abgesetzt werden.

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : false

`sun2000.0.inverter.x.control.battery.workingModeSettings` : 2 (Maximise self consumption)

Alternativ kann die Funktion [Erzwungenes-Laden-und-Entladen-der-Batterie-(Force-charge-discharge-battery)](https://github.com/bolliy/ioBroker.sun2000/wiki/Erzwungenes-Laden-und-Entladen-der-Batterie-(Force-charge-discharge-battery)) zum Laden der Hausbatterie genutzt werden.

## Speicherlade-/entladeleistung begrenzen
Gerade bei der Verwendung einer Wallbox möchte man die Entladung seines Hausspeichers begrenzen. Der Hausspeicher ist i.a. kleiner ausglegt als der des E-Autos. Eine völlige Entladung des Hauspeichers über die Wallbox ist nicht sonderlich sinnvoll. Dabei würden nur unnötige Lade- und Entlade-Zyklen für den Hausspeicher entstehen.

`sun2000.0.inverter.x.control.battery.maximumDischargingPower` : 500 (begrenzt die Entladeleistung auf 500W)

`sun2000.0.inverter.x.control.battery.maximumChargingPower` : 4000 (begrenzt die Ladeleistung auf 4kW)

## Einstellung der Speicherladegrenzen (SOC)
Die Effizienzverluste des Speichersystems (Huawei Luna2000) sind gerade in den Wintermonaten prozentual sehr groß. Deshalb wurde folgender Wunsch aus der Community herangetragen: "Steuerung des min SOC abends um ca. 22:00 Uhr den SOC z.B. auf 20% setzen, so dass bei geringem Hausverbrauch nicht mehr entladen wird und das System in den Ruhemodus geht. Morgens um ca. 06:30, wenn wir aufstehen, min SOC auf 5% runter, so dass die Batterie bei etwas höherem Hausverbrauch effizienter entlädt, als das nachts der Fall wäre." 

`sun2000.0.inverter.x.control.battery.chargingCutoffCapacity` : 90 (Aufladung der Batterie auf SOC 90% begrenzen)

`sun2000.0.inverter.x.control.battery.dischargeCutoffCapacity` : 10 (Entladung der Batterie auf SOC 10% begrenzen)

## Einstellung der Speicherentladegrenze für den Notstrombetrieb (Backup Power SOC)

Wer eine Backup Box besitzt kann bei einem Netzstromausfall die Lasten im Backup-Modus mit Strom aus der Batterie versorgen. Im netzgekoppelten Modus entlädt sich die Batterie nur bis zum "Backup Power SOC". Der "Backup Power SOC" der Notstromversorgung hat eine höhere Priorität als die "dischargeCutoffCapacity". Wenn beispielsweise der "dischargeCutoffCapacity" Wert auf 10 % und der "Backup Power SOC" der Notstromversorgung auf 20 % eingestellt ist, stoppt die Entladung der Batterie beim Erreichen des SOC von 20 % .

`sun2000.0.inverter.x.control.battery.backupPowerSOC` : 20 (Entladung der Batterie auf SOC 20% für den Notstrombetrieb begrenzen)

Quelle: https://support.huawei.com/enterprise/en/doc/EDOC1100167258/e85f8ed5/setting-the-grid-tied-and-off-grid-ess-mode

## Erzwungenes Laden und Entladen der Batterie (Force charge discharge battery)

https://github.com/bolliy/ioBroker.sun2000/wiki/Erzwungenes-Laden-und-Entladen-der-Batterie-(Force-charge-discharge-battery)

## Verarbeitung der Sollwerte durch den Adapter

https://github.com/bolliy/ioBroker.sun2000/wiki/Verarbeitung-der-Sollwerte

---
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

Ist das erledigt, steht für das Laden aus dem Netz über die Emma der **TOU-Modus
(Time of Use)** zur Verfügung.

### Alle laufenden Ladevorgänge zunächst stoppen

`sun2000.0.inverter.0.control.battery.forcibleChargeOrDischarge` : 0 (stoppen, falls zuvor genutzt)

`sun2000.0.emma.control.battery.ESSControlMode` : 2 (maximaler Eigenverbrauch)

### TOU aktivieren (Adapterkonfiguration)

In der Adapterkonfiguration unter dem Reiter **"Energy Control"** die Option
`Create default TOU settings` aktivieren, speichern und den Adapter neu starten.
Im Log sollte anschließend u. a. erscheinen:

`emma control: The default TOU setting are transferred`
`emma control: service queue initialized`

### Laden über TOU starten

`sun2000.0.emma.control.battery.ESSControlMode` : 5 (TOU – Time of Use)

`sun2000.0.emma.control.battery.tou.maximumPowerForChargingFromGrid` : 1 (Ladeleistung aus dem Netz in kW, hier 1 kW)

Nach ca. 1–2 Minuten sollte der Speicher aus dem Netz geladen werden.

### Laden über TOU wieder beenden

`sun2000.0.emma.control.battery.ESSControlMode` : 2 (maximaler Eigenverbrauch)

> Die individuellen Lade-/Entlade-Zeitfenster des TOU-Modus lassen sich
> darüber hinaus feingranular über
> `sun2000.0.emma.control.battery.tou.chargeDischargeTimeWindows` konfigurieren
> — siehe [Time of Use control (TOU)](https://github.com/bolliy/ioBroker.sun2000/wiki/Time-of-Use-control-(TOU)).






 