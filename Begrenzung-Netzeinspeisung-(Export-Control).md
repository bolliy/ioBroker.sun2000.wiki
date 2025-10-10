> [!NOTE]
> This description is only valid when using an **SDongle**

## Einspeisebegrenzung (Export Limitation)
Über die Funktion Export control kann die Netzeinspeisung begrenzt oder unterbunden werden.
Diese Funktion steht allerdings den SmartLogger NutzerInnen (noch) nicht zur Verfügung.

Über den Pfad sun2000.0.inverter.0.control.grid gelangt man zu den Einstellwerten (Sollwerte).

### Keine Einspeiseleistung (Zero power grid connection)

`sun2000.0.inverter.0.control.grid.activePowerControlMode`= 5 

### Reduzierte Einspeiseleistung kW (Power limited grid connection kW)

`sun2000.0.inverter.0.control.grid.activePowerControlMode`= 6

`sun2000.0.inverter.0.control.grid.maximumFeedGridPower` = 2 (2 kW)

### Reduzierte Einspeiseleistung % (Power limited grid connection %)

`sun2000.0.inverter.0.control.grid.activePowerControlMode`= 7

`sun2000.0.inverter.0.control.grid.maximumFeedGridPower_percent` = 70 (70 %)

## Keine Einspeisebegrenzung (no Export Limitation)

`sun2000.0.inverter.0.control.grid.activePowerControlMode`= 0

## Verarbeitung der Sollwerte

https://github.com/bolliy/ioBroker.sun2000/wiki/Verarbeitung-der-Sollwerte


## Links:
https://photomate.zendesk.com/hc/en-gb/articles/5701625507485-Export-limitation-for-SUN2000-inverters-via-FusionSolar-App

https://solar.huawei.com/download?p=%2F-%2Fmedia%2FSolarV4%2Fsolar-version2%2Feurope%2Fch-de%2Fservice-support%2Fdownload%2Fnew-pdf%2FAnleitung-Netz-Schutzfunktionen_20240208.pdf





