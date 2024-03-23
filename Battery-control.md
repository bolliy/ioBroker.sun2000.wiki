# Beispiel Szenarien
Für die kommende neue Testversion v0.6.0 möchte ich anhand einiger Beispiele die neuen Möglichkeiten aufzeigen.

Über den Pfad `sun2000.0.inverter.x.control.battery` gelangt man zu den Einstellwerten (Sollwerte). Das `x` steht für den index des Wechselrichtes (0..5).

## Laden des Speichers ac-seitig
Überschüssige Energie aus einem ac-seitig angeschlossenen Stromerzeugers (z.B. eine zusätzliche kleine PV-Anlage ohne Speicher) soll in der LUNA2000 gespeichert werden.

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : true

`sun2000.0.inverter.x.control.battery.workingModeSettings` : 2 (Maximise self consumption)

## Laden des Speichers über dynamische Stromtarife
Durch das Laden des Hausspeichers oder des Elektroautos in Zeiten niedriger Strompreise (zum Beispiel nachts, wenn die Nachfrage gering ist) kann der Nutzer Geld sparen. 

Zuerst muss über den Konfigurationstab "Battery control" die Checkbox `Create default TOU settings` aktiviert werden. Sofern der "workingModeSettings" auf "2" eingestellt war, wird ein einfacher TOU (Time of use) Zeitplan erstellt und zu den Wechselrichtern mit angeschlossenem Speicher übertragen. Der Zeitplan sieht vor, dass zu jeder Zeit Energie aus dem öffentlichen Netz geladen wird. Aktiviert wird dieser TOU-Zeitplan erst durch den "workingModeSettings" : "5". 

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : true

`sun2000.0.inverter.x.control.battery.workingModeSettings` : 5 (TOU)

Zusätzlich können die Ladeleistung aus dem Netz und die Ladekapazitätzgrenze eingestellt werden.

`sun2000.0.inverter.x.control.battery.powerOfChargeFromGrid` : 5000 (Ladeleistung aus dem Netz mit 5kW)

`sun2000.0.inverter.x.control.battery.gridChargeCutoffSOC` : 50 (Ladung aus dem Netz wird bei SOC 50% beendet)

Soll der Ladevorgang aus dem Netz wieder beendet werden, müssen folgende Befehle abgesetzt werden.

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : false

`sun2000.0.inverter.x.control.battery.workingModeSettings` : 2 (Maximise self consumption)


## Speicherlade-/entladeleistung begrenzen
Gerade bei der Verwendung einer Wallbox möchte man die Entladung seines Hausspeichers begrenzen. Der Hausspeicher ist i.a. kleiner ausglegt als die des E-Autos. Eine völlige Entladung des Hauspeichers über die Wallbox ist nicht sonderlich sinnvoll. Dabei würden nur unnotige Lade- und Entlade-Zyklen für den Hausspeicher entstehen.

`sun2000.0.inverter.x.control.battery.maximumDischargePower` : 500 (begrenzt die Entladeleistung auf 500W)

`sun2000.0.inverter.x.control.battery.maximumChargePower` : 4000 (bgrenzt die Ladeleistung auf 4kW - max. 5kW)

## Einstellung der Speicherladegrenzen (SOC)
Die Effizienzverluste des Speichersystems (Huawei Luna2000) sind gerade in den Wintermonaten prozentual sehr groß. Deshalb wurde folgender Wunsch aus der Community herangetragen: "Steuerung des min SOC abends um ca. 22:00 Uhr den SOC z.B. auf 20% setzen, so dass bei geringem Hausverbrauch nicht mehr entladen wird und das System in den Ruhemodus geht. Morgens um ca. 06:30, wenn wir aufstehen, min SOC auf 5% runter, so dass die Batterie bei etwas höherem Hausverbrauch effizienter entlädt, als das nachts der Fall wäre." 

`sun2000.0.inverter.x.control.battery.chargingCutoffCapacity` : 90 (Aufladung der Batterie wird bei SOC 90% begrenzen)

`sun2000.0.inverter.x.control.battery.dischargeCutoffCapacity` : 10 (Entladung der Batterie wird bei SOC 10% begrenzen)

## Verarbeitung der Sollwerte durch den Adapter

Erst wenn der Adapter auf "grün" (Verbunden mit Gerät oder Dienst) umgeschaltet hat, wird mit der Verabeitung der Sollwerte begonnen.  
Durch eine Anwendung (VIS, blockly, js etc.) wird ein **Sollwert** in einen Datenpunkt geschrieben. Dieser bleibt so lange unbestätigt, bis dieser vom Adapter bestätigt wird. Durch das Setzen eines Sollwertes, wird im Adapter eine Weiterverarbeitung (Event) auslöst. 
Beispiel: Du möchtest mit einem Script die Entladeleistung auf 500W begrenzen und sendest den Befehl `500` an den Datenpunkt `maximumDischargePower`. Der sun2000 Adapter, der die Wechselrichter verwaltet, empfängt den Befehl und versucht den Sollwert an den WR zu weiterzuleiten. Hat der WR die Änderung angenommen, bestätigt der Adapter den Befehl `maximumDischargePower` mit dem „Ack“-Flag (acknowledge) [Eingehende Eklärung](https://www.machs-smart.de/datenpunkte-steuern-aktualisieren-ack-bestaetigt/).

Vom Absetzen des Befehls (also das Schreiben des Sollwertes) bis zum Bestätigen des Sollwertes vergehen einige Sekunden. Sollte der Sollwert nach 1 Minute nicht bestätigt worden sein, kann ein Blick ins Log Aufschluß über die Ursache geben.   
    











 