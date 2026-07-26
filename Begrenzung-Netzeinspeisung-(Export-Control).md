
> **Hinweis**
> Diese Beschreibung gilt für die Nutzung eines **SDongle**. Für Anlagen mit **Emma** siehe den eigenen Abschnitt weiter unten.

## Einspeisebegrenzung (Export Limitation)

Über die Funktion Export control kann die Netzeinspeisung begrenzt oder unterbunden werden.
Diese Funktion steht allerdings den SmartLogger NutzerInnen (noch) nicht zur Verfügung.

Über den Pfad `sun2000.0.inverter.0.control.grid` gelangt man zu den Einstellwerten (Sollwerten).

### Keine Einspeiseleistung (Zero power grid connection)

`sun2000.0.inverter.0.control.grid.activePowerControlMode` = 5

### Reduzierte Einspeiseleistung kW (Power limited grid connection kW)

`sun2000.0.inverter.0.control.grid.activePowerControlMode` = 6
`sun2000.0.inverter.0.control.grid.maximumFeedGridPower` = 2 (2 kW)

### Reduzierte Einspeiseleistung % (Power limited grid connection %)

`sun2000.0.inverter.0.control.grid.activePowerControlMode` = 7
`sun2000.0.inverter.0.control.grid.maximumFeedGridPower_percent` = 70 (70 %)

## Keine Einspeisebegrenzung (no Export Limitation)

`sun2000.0.inverter.0.control.grid.activePowerControlMode` = 0

---

## Einspeisebegrenzung über Emma

*(neu, ab der Adapter-Version 2.6.0, in der [Issue #285](https://github.com/bolliy/ioBroker.sun2000/issues/285) umgesetzt wurde)*

Besitzt die Anlage statt eines SDongle eine **Emma**, stehen eigene Modbus-Register für die Begrenzung der Einspeisung am Netzanschlusspunkt zur Verfügung. Diese wurden auf Basis der SmartHEMS-Modbus-Referenz (Firmware V100R025C00SPC115) ergänzt.

Der Zugriff erfolgt über den Pfad `sun2000.0.emma.control.grid.*` (statt `inverter.0.control.grid.*`).

### Steuerungsmodus (Power control mode at grid connection point)

`sun2000.0.emma.control.grid.activePowerControlMode` (reg: 40100)

- 0 = unbegrenzt (Standard)
- 5 = keine Einspeisung (Zero power grid connection)
- 6 = begrenzte Einspeisung in kW
- 7 = begrenzte Einspeisung in %

### Begrenzungsmodus (Limitation mode)

`sun2000.0.emma.control.grid.limitationMode` (reg: 40101)

- 0 = Gesamtleistung
- 1 = Einzelphasenleistung

### Reduzierte Einspeiseleistung kW

`sun2000.0.emma.control.grid.activePowerControlMode` = 6
`sun2000.0.emma.control.grid.maximumFeedGridPower` (reg: 40107) = 2 (2 kW)

### Reduzierte Einspeiseleistung %

`sun2000.0.emma.control.grid.activePowerControlMode` = 7
`sun2000.0.emma.control.grid.maximumFeedGridPower_percent` (reg: 40109) = 70 (70 %)

### Dreiphasen-Ungleichgewichtsregelung (Three-phase imbalance control)

`sun2000.0.emma.control.grid.threePhaseImbalanceControl` (reg: 40110) = true / false

> Diese Register werden nur geschrieben, wenn ein Zähler (`meter`) an der Emma konfiguriert ist, da die Regelung am Netzanschlusspunkt sonst nicht sinnvoll ist.

### Verwandt, aber kein Export Control: SmartGuard

Ebenfalls über Emma steuerbar, aber thematisch eher zur Backup-/Notstromversorgung als zur Einspeisebegrenzung gehörend (siehe [Issue #285](https://github.com/bolliy/ioBroker.sun2000/issues/285)):

- `sun2000.0.emma.control.smartGuard.powerSupplyConfiguration` (reg: 41214) – Stromversorgungskonfiguration: 0 = keine, 1 = nur Netz, 2 = Netz + Generator, 3 = nur Generator
- `sun2000.0.emma.control.smartGuard.considerMainsFaultyIf` (reg: 41215) – Netz als gestört betrachten, wenn: 0 = offen, 1 = geschlossen

---

## Verarbeitung der Sollwerte

<https://github.com/bolliy/ioBroker.sun2000/wiki/Verarbeitung-der-Sollwerte>

## Links

- <https://photomate.zendesk.com/hc/en-gb/articles/5701625507485-Export-limitation-for-SUN2000-inverters-via-FusionSolar-App>
- <https://solar.huawei.com/download?p=%2F-%2Fmedia%2FSolarV4%2Fsolar-version2%2Feurope%2Fch-de%2Fservice-support%2Fdownload%2Fnew-pdf%2FAnleitung-Netz-Schutzfunktionen_20240208.pdf>
- SmartHEMS Modbus Interface Definitions (V100R025C00SPC115), siehe Anhang in [Issue #285](https://github.com/bolliy/ioBroker.sun2000/issues/285)

You think the adapter is great and would like to support my work. So I'm happy about [donation](https://www.paypal.com/donate/?hosted_button_id=ZTX3VP9LZBDCG).

---
---

## 2) ENGLISH (full translation)

> **Note**
> This description applies when using an **SDongle**. For systems with an **Emma**, see the dedicated section below.

## Export Limitation (Einspeisebegrenzung)

The export control function allows the grid feed-in power to be limited or completely blocked.
This function is (currently) not available to SmartLogger users.

The setpoints can be found under the path `sun2000.0.inverter.0.control.grid`.

### Zero power grid connection (no feed-in)

`sun2000.0.inverter.0.control.grid.activePowerControlMode` = 5

### Power limited grid connection (kW)

`sun2000.0.inverter.0.control.grid.activePowerControlMode` = 6
`sun2000.0.inverter.0.control.grid.maximumFeedGridPower` = 2 (2 kW)

### Power limited grid connection (%)

`sun2000.0.inverter.0.control.grid.activePowerControlMode` = 7
`sun2000.0.inverter.0.control.grid.maximumFeedGridPower_percent` = 70 (70 %)

## No Export Limitation

`sun2000.0.inverter.0.control.grid.activePowerControlMode` = 0

---

## Export limitation via Emma

*(new — added once [issue #285](https://github.com/bolliy/ioBroker.sun2000/issues/285) has been implemented; please check the changelog for the exact adapter version)*

If the system uses an **Emma** instead of an SDongle, dedicated Modbus registers are available for limiting the feed-in power at the grid connection point. These were added based on the SmartHEMS Modbus reference (firmware V100R025C00SPC115).

These states are accessed under the path `sun2000.0.emma.control.grid.*` (instead of `inverter.0.control.grid.*`).

### Power control mode at grid connection point

`sun2000.0.emma.control.grid.activePowerControlMode` (reg: 40100)

- 0 = unlimited (default)
- 5 = zero power grid connection
- 6 = limited feed-in power in kW
- 7 = limited feed-in power in %

### Limitation mode

`sun2000.0.emma.control.grid.limitationMode` (reg: 40101)

- 0 = total power
- 1 = single-phase power

### Power limited grid connection (kW)

`sun2000.0.emma.control.grid.activePowerControlMode` = 6
`sun2000.0.emma.control.grid.maximumFeedGridPower` (reg: 40107) = 2 (2 kW)

### Power limited grid connection (%)

`sun2000.0.emma.control.grid.activePowerControlMode` = 7
`sun2000.0.emma.control.grid.maximumFeedGridPower_percent` (reg: 40109) = 70 (70 %)

### Three-phase imbalance control

`sun2000.0.emma.control.grid.threePhaseImbalanceControl` (reg: 40110) = true / false

> These registers are only written if a meter is configured on the Emma, since regulation at the grid connection point would not make sense otherwise.

### Related, but not export control: SmartGuard

Also controllable via Emma, but conceptually part of backup/emergency power supply rather than export control (see [issue #285](https://github.com/bolliy/ioBroker.sun2000/issues/285)):

- `sun2000.0.emma.control.smartGuard.powerSupplyConfiguration` (reg: 41214) – power supply configuration: 0 = none, 1 = mains only, 2 = mains + generator, 3 = generator only
- `sun2000.0.emma.control.smartGuard.considerMainsFaultyIf` (reg: 41215) – consider mains to be faulty if: 0 = open, 1 = closed

---

## Processing of setpoints

<https://github.com/bolliy/ioBroker.sun2000/wiki/Verarbeitung-der-Sollwerte>

## Links

- <https://photomate.zendesk.com/hc/en-gb/articles/5701625507485-Export-limitation-for-SUN2000-inverters-via-FusionSolar-App>
- <https://solar.huawei.com/download?p=%2F-%2Fmedia%2FSolarV4%2Fsolar-version2%2Feurope%2Fch-de%2Fservice-support%2Fdownload%2Fnew-pdf%2FAnleitung-Netz-Schutzfunktionen_20240208.pdf>
- SmartHEMS Modbus Interface Definitions (V100R025C00SPC115), see attachment on [issue #285](https://github.com/bolliy/ioBroker.sun2000/issues/285)

You think the adapter is great and would like to support my work. So I'm happy about [donation](https://www.paypal.com/donate/?hosted_button_id=ZTX3VP9LZBDCG).
