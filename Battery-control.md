# Beispiel Szenarien
Für die kommende neue Testversion v1.0.0 möchte ich anhand einiger Beispiele die Möglichkeiten der Anwendung aufzeigen.

## AC-seitiges Laden der Batterie
Überschüssige Energie aus einem AC-seitig angeschlossenen Stromerzeugers (z.B. eine zusätzliche kleine PV-Anlage ohne Speicher) soll ebenfalls in der LUNA2000 gespeichert werden.

`sun2000.0.inverter.0.control.battery.chargeFromGridFunction` : true

`sun2000.0.inverter.0.control.battery.workingModeSettings` : 2 (Maximise self consumption)



 