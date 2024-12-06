Sofern kein Licht auf die Solarmodule fällt und der Speicher bis auf MinSOC des Speichers entladen wurde, geht das Speichersystem (BMS) automatisch in den SLEAP_MODE.

Um das Speicherssystem aufzuwecken, muss das ac-seitige Laden des Speichers aktiviert werden. 

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : true

Nach 30 - 45 Minuten nach Absetzen des Befehls wacht dann der Inverter und das Speichersystem auf.

