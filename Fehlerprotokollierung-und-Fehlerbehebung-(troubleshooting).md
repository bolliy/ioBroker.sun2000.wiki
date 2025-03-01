 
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

1. Überprüfe, ob auf allen Geräten die aktuelle Firmware läuft. Ansonsten kann es zu Funktionsstörungen zwischen den Geräteeinheiten kommen.
https://photomate.zendesk.com/hc/en-gb/articles/4867806234525-SDongle-firmware-upgrade-by-FushionSolar-SUN2000-APP 
2. Die Huawei modbus Implementierung ist leider nicht multi-client-fähig. Es können also nicht mehrere modbus-clients gleichzeitig auf die modbus-Schnittstelle zugreifen.
Deshalb bitte hierfür den modbus proxy des Adapters verwenden.
Siehe: https://github.com/bolliy/ioBroker.sun2000/wiki/Modbus-Proxy
3. Sofern man auf dem FusionSolar Web Portal die Batteriekonfiguration aufruft, wird der SDongle aufgefordert seine Daten dauerhaft zu aktualisieren. Dieses kann zu Timeout-Fehlermeldung im Adapter führen.