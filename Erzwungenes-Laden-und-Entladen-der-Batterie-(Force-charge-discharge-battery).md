
## Erzwungenes Laden (Forcible Charge)
Die Batterie kann für eine bestimmte Dauer oder auf einen bestimmten SoC-Wert zwangsweise aufgeladen werden. Während einer erzwungenen Ladung, wird die Solarleistung genutzt bevor der Stromverbrauch des Hauses gedeckt wird.

Alle hier vorgestellten Einstellungen können nur ausgeführt werden, sofern sich das Speichersystem im RUNNING Mode befindet. Ansonsten muss der [Speicher aufgeweckt](https://github.com/bolliy/ioBroker.sun2000/wiki/Speichersystem-aufwecken-(wake-up-Luna)) werden.  

Über den Pfad sun2000.0.inverter.x.control.battery gelangt man zu den Einstellwerten (Sollwerte). Das x steht für den index des Wechselrichtes (0..4).

### Erzwungenes Laden bis zur SoC Grenze (Forcible Charge to a SoC level) 

`sun2000.0.inverter.x.control.battery.forcibleChargePower` = 2500 (2500 W)

`sun2000.0.inverter.x.control.battery.targetSOC` = 100 (100 %) 

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischargeSettingMode` = 1 (Energie)

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischarge` = 1 (Laden)

Sofern zum erzwungenen Laden der Batterie neben der Solarerzeugung auch das Stromnetz genutzt werden soll (funktioniert nicht beim Einsatz einer [Emma](https://github.com/bolliy/ioBroker.sun2000/wiki/Emma)):

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : true

### Erzwungenes Laden für eine Dauer (Forcible Charge for duration)

`sun2000.0.inverter.x.control.battery.forcibleChargePower` = 2500 (2500 W)

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischargeSettingMode` = 0 (Dauer)

`sun2000.0.inverter.x.control.battery.forcedChargingAndDischargingPeriod` = 120 (0..1440 Minuten)

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischarge` = 1 (Laden)

Sofern zum erzwungenen Laden der Batterie neben der Solarerzeugung auch das Stromnetz genutzt werden soll (funktioniert nicht beim Einsatz einer [Emma](https://github.com/bolliy/ioBroker.sun2000/wiki/Emma)):

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : true

## Erzwungenes Entladen (Forcible Discharge)

Die Batterie kann für eine bestimmte Dauer oder bis zu einem bestimmten SoC-Wert zwangsweise entladen werden. Dadurch wird der Wechselrichter ggf. gezwungen Strom ins Netz einzuspeisen.

### Erzwungenes Entladen bis zur SoC Grenze (Forcible Discharge to a SoC level) 

`sun2000.0.inverter.x.control.battery.forcibleDischargePower` = 2500 (2500 W)

`sun2000.0.inverter.x.control.battery.targetSOC` = 0 (0 %) 

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischargeSettingMode` = 1 (Energie)

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischarge` = 2 (Entladen)

### Erzwungenes Entladen für eine Dauer (Forcible Discharge for duration)

`sun2000.0.inverter.x.control.battery.forcibleDischargePower` = 2500 (2500 W)

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischargeSettingMode` = 0 (Dauer)

`sun2000.0.inverter.x.control.battery.forcedChargingAndDischargingPeriod` = 120 (0..1440 Minuten)

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischarge` = 2 (Entladen)

## Erzwungenes Laden und Entladen beenden (Stop Forcible charge or discharge)

Beendet den erzwungenen Lade bzw. Entladevorgang.

`sun2000.0.inverter.x.control.battery.forcibleChargeOrDischarge` = 0 (stoppen)

## Verarbeitung der Sollwerte

https://github.com/bolliy/ioBroker.sun2000/wiki/Verarbeitung-der-Sollwerte

## Links:
https://photomate.zendesk.com/hc/en-gb/articles/4907714793629-How-to-enable-force-charge-discharge-battery







