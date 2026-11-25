## Standby Detektierung des Adapters

Sofern keine Spannung über die PV-Module am Wechselrichter anliegt, wechselt der SUN2000 Wechselrichter automatisch in den Standby-Modus. Wenn wieder Licht auf die Module fällt wird dieses vom Wechselrichter erkannt und er wechselt wieder in den "normalen" Betriebsmodus. Falls an diesen Wechselrichter eine Batterie angeschlossen ist wird der Betriebszustand der Batterie berücksichtigt.

Ist der Wechselrichter im Standby/shurdown-Modus können u.U. keine Daten per modbus-tcp abgefragt werden. Deshalb überprüft der sun2000 Adapter laufend den Betriebsmodus.
Wurde ein Zustand erkannt in dem keine Daten per modbus abgefragt werden können, erfolgt jede Minute eine verdeckte Anfrage (Fehlermeldungen werden unterdrückt) an den deviceStatus (Reg: 32089). Alle Datenpunkte des Inverters verharren unverändert auf dem alten Wert. Falls an dem in standby befindlichen sun2000 WR auch noch der Smart Power Sensor ageschlossen ist aktualisieren sich die Werte im Pfad `sun2000.0.meter` ebenfalls nicht.

Bitte überprüfe, ob in den Systemeinstellungen von dem ioBroker **Längengrad** und **Breitengrad** korrekt hinterlegt sind. Ansonsten funtioniert die Standby Detektierung nicht korrekt.

  

 

