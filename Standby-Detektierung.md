## Standby Detektierung des Adapters

Sofern keine Spannung über die PV-Module am Wechselrichter anliegt, wechselt der SUN2000 Wechselrichter automatisch in den Standby-Modus. Erst wenn wieder Licht auf die Module fällt, wird dieses vom Wechselrichter erkannt und wechselt wieder in den "normalen" Betriebsmodus. Falls an dem Wechselrichter eine Batterie angeschlossen ist, wird der Betriebszustand der Batterie berücksichtigt.

Ist der Wechselrichte im Standby-Modus können u.U. keine Daten per modbus-tcp abgefragt werden. Deshalb überprüft der sun2000 Adapter laufend den Betriebsmodus. Im Standby erfolgen keine Abfragen des Adapters an den Wechselrichter bis zum nächsten Sonnenaufgang. Dann startet der Adapter automatisch mit seinen Abfragen. In dieser Zeit kann es also weiterhin zu einigen Fehlern im Log des Adapters kommen. 

Bitte überprüfe ob in den Systemeinstellungen von dem ioBroker **Längengrad** und **Breitengrad** korrekt hinterlegt sind. Ansonsten funtioniert die Standby Detektierung nicht.

  

 

