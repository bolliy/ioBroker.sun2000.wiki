
## Export Limitation (Einspeisebegrenzung)

## Export limitation via sDongle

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
