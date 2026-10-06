
> [!WARNING]
Older SDongle will eventually freeze and become offline. In this case firmware **V200R022C10SPC126** is recommended for the sDongle.

> [!NOTE]
Download the sDongle firmware https://support.huawei.com/enterprise/en/fusionsolar/sdongle-pid-23826585/software

Neben dem [Adapterlog](https://www.youtube.com/watch?v=-1PCHancttc)  wird zusätzlich im Datenpunkt „**sun2000.x.info.JSONhealth**“ ein JSON ("JavaScript Object Notation") jede Minute gespeichert, der Informationen zum Zustand des Adapters beinhaltet.  Der Eigenschaftswert von errorSumCounter gibt Auskunft, wie viele modbus-Abfragen vom Inverter seit dem Start des Adapters mit einem Fehler quittiert wurden. 

`
{
  ...
    "stat": {
      "successSumCounter": 84395,
      "errorSumCounter": 850,
   "ETIMEDOUT":115
    },
 ...   
}
`

Sofern der Anteil von „**errorSumCounter**“ über ca. 2% von „**successSumCounter**“ beträgt und darüber hinaus auch der Eigenschaftswert "**ETIMEDOUT**" mit einem Wert > 0 belegt ist, wäre Folgendes zu beachten:

1. Überprüfe, ob auf allen Geräteeinheiten außer auf dem SDongle (siehe Pkt. 4) die aktuelle Firmware läuft. Ansonsten kann es zu Funktionsstörungen zwischen den Geräteeinheiten kommen.
Updateanleitung: https://photomate.zendesk.com/hc/en-gb/articles/5284293701149-Upgrade-firmware-of-SUN2000-Inverter-via-fusionsolar-app 

2. Die Huawei modbus Implementierung ist leider nicht multi-client-fähig. Es können also nicht mehrere modbus-clients gleichzeitig auf die modbus-Schnittstelle zugreifen.
Deshalb bitte hierfür den modbus proxy des Adapters verwenden.
Siehe: https://github.com/bolliy/ioBroker.sun2000/wiki/Modbus-Proxy
3. Sofern man über FusionSolar die "Echtzeitdaten"-Aktualisierung einschaltet oder die Batteriekonfiguration aufruft, wird der SDongle aufgefordert seine Daten dauerhaft zu aktualisieren. Dieses kann zu Timeout-Fehlermeldung im Adapter führen.
4. Sofern ein älterer sDongle eingesetzt wird, ist folgendes zu beachten. sDongle Hardware mit der **STM32F427 CPU** können nur ohne Timeout-Fehler mit einer Firmware bis Version **V200R022C10SPC126** betrieben werden. Zur Zeit ist nur eine frühere Version V200R022C10SPC114 auf dem Huawei Portal https://support.huawei.com/enterprise/en/fusionsolar/sdongle-pid-23826585/software verfügbar. In diesem Fall ist ein [Downgrade](https://wattkraft-de.zendesk.com/hc/de-de/articles/18525839524114-Update-SDongle) des SDongle Firmware notwendig.
 Weitere interessante Hintergrundinformationen zum Thema sDongle findet ihr hier im evcc Forum: https://github.com/evcc-io/evcc/discussions/22534
5. Desweiteren sollte bei vermehrtem Auftreten von TimeOut-Fehlern der Aktivierungsintervall deutlich (>15 Sekunden) vergrößert werden. Da gerade ältere sDongle-Hardware schnell durch viele modbus-Abfragen überfordert ist. 

Ansonsten ist anzumerken, dass Timeout-Fehlermeldungen gerade im Winter beim vermehrten Umschalten des Betriebsstatus `sun2000.x.inverter.x.deviceStatus` zu erwaten sind.


