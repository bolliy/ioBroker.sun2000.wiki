## Verarbeitung der Sollwerte durch den Adapter

Erst wenn der Adapter auf "grün" (Verbunden mit Gerät oder Dienst) umgeschaltet hat, wird mit der Verarbeitung der Sollwerte begonnen.  
Durch eine Anwendung (VIS, blockly, js etc.) wird ein **Sollwert** in einen Datenpunkt geschrieben. Dieser bleibt so lange unbestätigt, bis dieser vom Adapter bestätigt wird. Durch das Setzen eines Sollwertes wird im Adapter eine Weiterverarbeitung (Event) auslöst.
 
Beispiel: Du möchtest mit einem Script die Entladeleistung auf 500W begrenzen und sendest den Befehl `500` an den Datenpunkt `sun2000.0.inverter.0.control.battery.maximumDischargePower`. Der sun2000 Adapter, der die Wechselrichter verwaltet, empfängt den Befehl und versucht, den Sollwert an den Wechselrichter weiterzuleiten. Hat der Wechselrichter die Änderung angenommen bestätigt der Adapter den Befehl `maximumDischargePower` mit dem „Ack“-Flag (acknowledge). [Eingehende Eklärung](https://www.machs-smart.de/datenpunkte-steuern-aktualisieren-ack-bestaetigt/)

> [!NOTE]
> In Blockly bitte den Funktionsblock "steuere" und **nicht** "aktualisiere" verwenden um neuen Sollwert zu schreiben. Ansonsten wird der Sollwert nicht verarbeitet, da das Ack-Flag bereits gesetzt ist. (https://youtu.be/p5FyeifYUnw)
>

Vom Absetzen des Befehls (also das Schreiben des Sollwertes) bis zum Bestätigen des Sollwertes vergehen einige Sekunden. Sollte der Sollwert nach 1 Minute nicht bestätigt worden sein kann ein Blick ins Log Aufschluß über die Ursache geben.   
    
