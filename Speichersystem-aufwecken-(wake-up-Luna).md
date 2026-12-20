Sofern kein Licht auf die Solarmodule fällt und der Speicher bis auf MinSOC entladen wurde, geht das Speichersystem (BMS) automatisch in den SLEAP_MODE.

Um das Speicherssystem aufzuwecken, muss das ac-seitige Laden des Speichers aktiviert werden. 

`sun2000.0.inverter.x.control.battery.chargeFromGridFunction` : true

30 - 45 Minuten nach Absetzen des Befehls wacht der Inverter und das Speichersystem auf.


### Neu Adapter sun2000 Beta 2.8.1: Wechselrichter/Batterie per Reset aufwecken (experimentell, Feedback erwünscht)

### Hintergrund
Bei neueren Wechselrichter Firmware-Versionen weckt das Setzen von control.battery.chargeFromGridFunction den Wechselrichter bzw. die Batterie nicht mehr aus Standby/Sleep auf. Das Laden aus dem Netz startet dann nicht.

### Neuer State
sun2000.0.inverter.x.control.wakeUp (Button, pro Wechselrichter). Er wird nicht automatisch ausgelöst, sondern manuell oder aus einem Skript (js, blockly, AI), z. B. direkt vor dem Setzen von chargeFromGridFunction.

### Was beim wake up passiert

Ist eine Batterie vorhanden wird deren Status (runningStatus) gelesen. STANDBY und RUNNING gelten als „wach“. Ohne Batterie wird der Gerätestatus des Wechselrichters geprüft.
Ist das System schon wach, passiert nichts.
Befindet sich der Wechselrichter im Shutdown (z. B. Netzausfall oder manuell abgeschaltet), wird er nicht aufgeweckt.
Andernfalls sendet der Adapter einen Reset (Register 40205). Danach wird der Status alle 30 Sekunden geprüft, maximal 6 Minuten lang. Jeder Schritt steht im Log (Info).

Konnte das System aufgeweckt werden (oder war es schon wach), setzt der Adapter den Button zurück und bestätigt mit ack=true. Sonst wird er ohne ack zurückgesetzt, und der Grund steht im Log.

### Meine Beobachtung
Bei mir geht der Wechselrichter nach dem Reset auch nachts ohne Sonneneinstrahlung für ca. 30 Minuten in den On-Grid-Modus. In dieser Zeit kann die Batterie geladen werden. chargeFromGridFunction sollte deshalb zeitnah nach dem Aufwecken gesetzt werden.

### Wichtig zu wissen

In dieser Testversion ist der Button mit allen Integrationen (sDongle, EMMA, sLogger) nutzbar. Der Reset ist eigentlich nur für den SDongle gedacht und nur dort getestet. Ob er mit SmartLogger oder EMMA etwas bewirkt, ist unbekannt. Bitte dort nur mit Vorsicht ausprobieren.
Nicht jede Hardware-/Firmware-Kombination reagiert darauf. Ich konnte es nur mit meiner Konstellation testen.
Der Reset unterbricht die Kommunikation mit dem Dongle für einige Zeit. Währenddessen sind Lesefehler und Warnungen im Log möglich.
Zwischen zwei Resets liegen mindestens 30 Minuten.

