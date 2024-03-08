## Daily Energy Yield 
Der vom Inverter zu Verfügung gestellte Wert "Daily Energy Yield" (Reg: 32114) beschreibt die Energie, die aus dem Wechselrichter in Richtung Hausnetz ausgeliefert wurde. Es ist nicht der PV Ertrag, wie man vielleicht vermuten könnte. Sofern eine Batterie angeschlossen ist, wird das Laden und das Entladen der Batterie für die Berechnung berücksichtigt.
```
Daily Input Yield = Daily Energy Yield + Battery Day Charge - Battery Day Discharge 
``` 

Übertragen auf die Datenpunkte im ioBroker:

```
sun2000.0.collected.dailyInputYield = sun2000.0.collected.dailyEnergyYield + sun2000.0.collected.currentDayChargeCapacity -sun2000.0.collected.currentDayChargeCapacity
```
Der Datenpunkt **dailyInputYield** ist also der Versuch den "Yield today" (heutiger Energieertrag) aus der FusionSolar App bzw. dem Portal nachzuempfinden. Korrekterweise berücksichtigt die Huawei Berechnung noch einen Speicherverlust von 3%.

```
sun2000.0.collected.dailyInputYield = sun2000.0.collected.dailyEnergyYield + (sun2000.0.collected.currentDayChargeCapacity - sun2000.0.collected.currentDayDischargeCapacity) * 0.97

```


