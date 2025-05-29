Die Berechnung des states `usableSurplusPower` kann über die states im Pfad `sun2000.x.control.usableSurplus` beeinflusst werden.  Negative nutzbare Überschussleistungswerte gehören der Vergangenheit an. 

**minSoc**
Unterhalb des minSoc (%) Wertes hat die Ladung der Hausbatterie Vorrang. Der nutzbare Überschuss wird ausschließlich durch die Netzeinspeiseleistung bestimmt. Steht unterhalb dieses Wertes mehr Erzeugungsleistung zur Verfügung als der Batteriespeicher aufnimmt, wird diese als Überschuss berücksichtigt. Ab dem minSoc Wertes wird neben der Netzeinspeiseleistung auch die Ladeleistung der Batterie als Überschussleistung gewertet.  

**bufferSoc**
Erlaubt die zusätzliche Nutzung der Hausbatterieleistung oberhalb des angegebenen bufferSoc (%) Wertes mit dem angegebenem bufferPower (W) Wert.

**bufferPower**
siehe bufferSoc

**bufferHysteresis**
Die Hysterese ist die Differenz zwischen dem bufferSoc, bei dem die Nutzung der Hausbatterie (bufferPower) zuschaltet (Einschaltpunkt) und dem bufferSoc, bei der sie wieder ausschaltet (Ausschaltpunkt). Eine größere Hysterese sorgt für weniger häufige Schaltungen, während eine kleinere Hysterese eine genauere Regelung ermöglicht.


**residualPower**
Sofern sich der Soc der Hausbatterie zwischen minSoc und bufferSoc befindet, legt der residualPower Wert den Soll-Arbeitspunkt der Überschussberechnung (Regelung) fest. Werte größer 0 verschieben den Arbeitspunkt in Richtung Hausspeicher-Laden bzw. Netzbezug; kleiner 0 Werte in Richtung Netzbezug.

**allowNegativeValue**
Normalerweise werden usableSurplusPower Werte < 0.1 kW auf 0 gesetzt. In der Regelungstechnik sind ebenfalls negative Regelabweichungen von Belang um eine möglichst kleine Regelabweichung zu erzielen. Mit dem Setzen von allowNegativeValue = true werden negative usableSurplusPower Werte zugelassen.