## Yield today
Der/dem einen oder anderen ist sicherlich schon aufgefallen, dass der "heutiger Energieertrag" (Yield today) aus der App und dem FusionSolar Portal nicht mit dem sun2000.0.collected.dailyEnergyYield übeinstimmt. Der `dailyEnergyYield` (Register 32114) beschreibt die Energie (AC, Wechselstrom), die aus dem Wechselrichter in Richtung Hausstromkreis für heute übertragen wurde. Also nicht - wie der Name vielleich suggeriert - der Tagesenergieertrag. 
Sofern eine Batterie angeschlossen ist, wird das Laden und das Entladen der Batterie bei der Berechnung berücksichtigt.

## dailyInputYield
Der Datenpunkt **dailyInputYield** repräsentiert den heutigen Energieertrag "Yield today" aus der FusionSolar App bzw. dem Portal. 
Korrekterweise berücksichtigt die Huawei Betrachtung noch einen Speicherverlust von ca. 3%. 

```
sun2000.0.collected.dailyInputYield = sum(sun2000.0.inverter.[0..n-1].derived.dailyActiveEnergy) + sun2000.0.collected.currentDayChargeCapacity - sun2000.0.collected.currentDayDischargeCapacity * 1.03
```
Der Ausdruck sum(sun2000.0.inverter.[0..n-1].derived.dailyActiveEnergy) bedeutet die Wirkenergy/Tag der Wechselricher. Der Datenpunkt sun2000.0.inverter.x.derived.dailyActiveEnergy über ein sog. Riemannsches Integral aus dem Datenpunkt sun2000.0.inverter.0.activePower ermittelt. 

## dailySolarYield
Nach meiner Auffassung erfüllt diese Ertragsberechnung von Huawei nicht unbedingt der Erwartung der NutzerInnen. Viel interssanter sollte doch die Ermittlung des [Solarertrages](https://de.wikipedia.org/wiki/Solarertrag) sein. 
Deshalb habe ich mich entschlossen über den InputPower (genauer: inputPowerWithEfficiencyLoss) mit einem sog. Riemannsches Integral (https://de.wikipedia.org/wiki/Riemannsches_Integral) die Solarleistung über die Zeitachse aufzusummieren und im State (Datenpunkt)

`sun2000.0.collected.dailySolarYield`

zu speichern. Die Effizenzverluste des Wechselrichter werden mit 2-8% je nach Sonnenindensität im Datenpunkt sun2000.x.inverter.x.derived.inputPowerWithEfficiencyLoss berücksichtigt.  
Das Riemannsches Integral benötigt einen ganzen Sonnentag um den korrekten Wert anzeigen zu können.

Effizenzverluste des Wechselrichters in Abhängigkeit der Eingangsleistung:
rot : 10% Effizenzverlust bei einer DC-Eingangsleistung von < 10% der Nennleistung des Wechselrichters
blau:  5% Effizenzverlust bei einer DC-Eingangsleistung von < 20% der Nennleistung des Wechselrichters
gün: ansonsten 2% Effizenzverlust

<img width="584" height="275" alt="161748272-9cbf0f6a-3a93-4fa4-8355-0f7d539e7566" src="https://github.com/user-attachments/assets/a0ad24e4-0e98-4905-8f0f-8a12d8255298" />



Links:

https://community.home-assistant.io/t/integration-solar-inverter-huawei-2000l/132350/1432

https://github.com/wlcrs/huawei_solar/wiki/Daily-Solar-Yield


