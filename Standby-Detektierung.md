## Standby Detektierung des Adapters

Sofern keine Spannung über die PV-Module am Wechselrichter anliegen, wechselt der SUN2000 Wechselrichter automatisch in den Standby-Modus. Sofern wieder Licht auf die Module fällt, wird dieses vom Wechselrichter erkannt und wechselt wieder in den "normalen" Betriebsmodus. Sofern an dem Wechselrichter eine Batterie angeschlossen ist, wird der Betriebszustand der Batterie berücksichtigt.

Falls sich der Wechselrichter im Standby-Modus befindet können u.U. keine Daten per modbus-tcp abgefragt werden. Deshalb überprüft der sun2000 Adapter laufend den Betriebsmodus der Wechselrichers. Im Standby des Wechslerichtes erfolgen keine Abfragen an den Wechselrichter bis zum nächsten Sonnenaufgang. Dann startet der Adapter wieder automatisch mit seinen Abfragen. In dieser Zeit kann es also weiterhin zu einiegen Fehlern im Log des Adapters kommen. 

Bitte überprüft ob in den Systemeinstellungen von dem ioBroker **Längengrad** und **Breitengrad** korrekt hinterlegt sind. Ansonsten funtioniert die Standby Detektierung nicht.

  

 

