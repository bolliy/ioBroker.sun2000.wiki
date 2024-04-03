## Standby Detektierung des Adapters

Sofern keine Spannung über die PV-Module am Wechselrichter anliegt, wechselt der SUN2000 Wechselrichter automatisch in den Standby-Modus. Erst wenn wieder Licht auf die Module fällt, wird dieses vom Wechselrichter erkannt und wechselt wieder in den "normalen" Betriebsmodus. Falls an dem Wechselrichter eine Batterie angeschlossen ist, wird der Betriebszustand der Batterie berücksichtigt.

Ist der Wechselrichter im Standby-Modus können u.U. keine Daten per modbus-tcp abgefragt werden. Deshalb überprüft der sun2000 Adapter laufend den Betriebsmodus.
Sofern der standby mode (deviceStatus == 0x0002) erkannt wird, erfolgt jede Minute nur noch eine verdeckte Anfrage (Fehlermeldungen werden unterdrückt) an den deviceStatus (Reg: 32089). Im standby können keine Daten vom Wechselrichter abgefragt werden, da diese Afragen ansonsten mit einem Timeout quittiert werden würden. Alle Datenpunkte des Inverters verharren unverändert auf dem alten Wert. Sofern an dem in standby befindlichen sun2000 WR auch noch der Smart Power Sensor ageschlossen ist, aktualisieren sich die Werte im Pfad `sun2000.0.meter` ebenfalls nicht.

Bitte überprüfe ob in den Systemeinstellungen von dem ioBroker **Längengrad** und **Breitengrad** korrekt hinterlegt sind. Ansonsten funtioniert die Standby Detektierung nicht.

  

 

