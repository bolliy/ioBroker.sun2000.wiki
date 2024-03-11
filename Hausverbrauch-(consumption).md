Der Hausverbrauch ist die Energie, die durch die Nutzung von elektrischen Geräten im Haus verbraucht wurde. 
Bezogen auf die Nutzung des Adapters sun2000 ergibt sich folgender Zusammenhang: 

`
sun2000.0.collected.consumptionToday = sun2000.0.collected.dailyEnergyYield - sun2000.0.collected.gridExportToday + sun2000.0.collected.gridImportToday
`

`
sun2000.0.collected.consumptionSum = sun2000.0.collected.accumulatedEnergyYield - sun2000.0.meter.positiveActiveEnergy + sun2000.0.meter.reverseActiveEnergy
`

Also die Energie aus den Wechselrichtern, abzüglich der ins öffentliche Netz eingespeisten Energie und zuzüglich der Energie aus dem öffentlichen Netz. 

  