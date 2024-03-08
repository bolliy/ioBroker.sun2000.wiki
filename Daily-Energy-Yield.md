Der vom Inverter zu Verfügung gestellte Wert "Daily Energy Yield" (Reg: 32114) beschreibt die Energie, die aus dem Wechselrichter in Richtung Hausnetz ausgeliefert wurde. Es ist nicht der PV Ertrag, wie man vielleicht vermuten könnte. Sofern eine Batterie angeschleossen ist, wird das Laden und das Entladen der Batterie für die Berechnung berücksichtigt.
```
Daily Input Yield = Daily Energy Yield - Battery Day Discharge + Battery Day Charge
```
Übertragen auf die Datenpunkte im ioBroker:

```
sun2000.0.collected.dailyInputYield = sun2000.0.collected.dailyEnergyYield - sun2000.0.collected.currentDayDischargeCapacity + sun2000.0.collected.currentDayChargeCapacity
```



