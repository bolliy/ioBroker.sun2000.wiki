Als Eigenverbrauch wird der produzierte Strom bezeichnet, der selbst genutzt und im Gebäude verbraucht wurde. Auch Strom, der in einem Stromspeicher später oder über eine Wallbox genutzt wird, zählt zum Eigenverbrauch. Dies schließt den eingespeisten und den aus dem Netz bezogenen Storm aus. 

## Den **Eigenverbrauch** würde ich so berechnen:
`
Self-consumption today = sun2000.0.collected.dailyEnergyYield - sun2000.0.collected.gridExportToday
`

`
Self-consumption = sun2000.0.collected.accumulatedEnergyYield - sun2000.0.meter.positiveActiveEnergy
`

Also die Energie aus den Wechselrichtern abzüglich der ins öffentliche Netz eingespeisten Energie.

## **Huawei** ermittelt den Eigenverbrauch in der FusionSolar App/Portal etwas anders:

`
Self-consumption today = sun2000.0.collected.dailyEnergyYield + sun2000.0.collected.currentDayChargeCapacity - sun2000.0.collected.currentDayDischargeCapacity - sun2000.0.collected.gridExportToday
`

`
Self-consumption = sun2000.0.collected.accumulatedEnergyYield + sun2000.0.collected.totalCharge - sun2000.0.inverter.0.battery.totalDischarge - sun2000.0.meter.positiveActiveEnergy
`

[Siehe hier in Dokumentation](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/calculation.md)

