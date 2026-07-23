
Ich möchte anhand eines Beispiels die Möglichkeiten aufzeigen.

Über den Pfad `sun2000.0.emma.control.battery` gelangt man zu den Einstellwerten (Sollwerte). 

Die Zusammenhänge in FusionSolar werden hier erklärt: https://support.huawei.com/enterprise/de/doc/EDOC1100312274/10ccd671/battery-control und https://support.huawei.com/enterprise/de/doc/EDOC1100338827/91f05cd6

Es gibt nach meinem jetzigen Kenntnisstand zwei Wege die Batterie(n) aus dem Netz aufzuladen:
Zuerst muss **[von AC-Seite laden](https://pvvis.de/know-how-huawei-ac-laden/)** aktiviert werden, da es zur Zeit (noch) keinen entsprechendes modbus Register zum Einstellen gibt.

<img width="1223" height="292" alt="499743406-f0880378-a78b-44e4-9e54-9ca91169d5e1" src="https://github.com/user-attachments/assets/d4e91dd1-80aa-430d-971b-874f98d67fb6" />


1. Über die Emma mittels **TOU**
   oder 
2. **Force-charge-discharge-battery**
https://github.com/bolliy/ioBroker.sun2000/wiki/Erzwungenes-Laden-und-Entladen-der-Batterie-(Force-charge-discharge-battery)

Beide Möglichkeiten gleichzeitig zu verwenden könnte schiefgehen;)

## Erstmal alle Ladevorgänge beenden
```
setState("sun2000.0.inverter.0.control.battery.forcibleChargeOrDischarge", 0);  //stop
setState("sun2000.0.emma.control.battery.ESSControlMode, 2); //2: maximum self-consumption
```

danach in die Adapterkonfigurtaion unter "Energy Control" TOU aktivieren

<img width="688" height="589" alt="grafik" src="https://github.com/user-attachments/assets/ecbcb09a-3354-43f9-bacf-ac87f9849726" />

Speichern und neu starten....

Im Adapter Log sollte dieses auftauchen:

```
sun2000.0 2025-10-10 07:19:32.735 info emma control: service queue initialized
sun2000.0 2025-10-10 07:19:32.730 info emma control: The default TOU setting are transferred
sun2000.0 2025-10-10 07:19:31.706 info inverter control: Service queue initialized
sun2000.0 2025-10-10 07:19:31.704 info inverter control: The default TOU setting are transferred
sun2000.0 2025-10-10 07:18:36.085 info Identified a Huawei SUN2000-xxxx model xxx for modbus ID x
sun2000.0 2025-10-10 07:18:34.037 info Connected Modbus TCP to x.x.x.:502
sun2000.0 2025-10-10 07:18:28.942 info Open Connection... 
```
> [!NOTE]
> Alternativ kann ab der Version 2.6.0 die Erfassung der Time of Use (TOU)-Funktion genutzt werden. Damit lassen sich feste Zeitfenster definieren, in denen der Akku entweder geladen oder entladen werden soll.
>
>https://github.com/bolliy/ioBroker.sun2000/wiki/Time-of-Use-control-(TOU)

## 1. TOU Mode einstellen
```
setState("sun2000.0.emma.control.battery.ESSControlMode, 5); //5: TOU (time of use)
setState("sun2000.0.emma.control.battery.tou.maximumPowerForChargingFromGrid, 1); // 1kW
```

und 1-2 Minuten warten....dann sollte der Speicher aus dem Netz geladen werden.

mit 
```
setState("sun2000.0.emma.control.battery.ESSControlMode, 2); //2: maximum self-consumption
```
den Ladevorgang beenden

## 2. Force-charge-discharge-battery
```
setState("sun2000.0.inverter.0.control.battery.forcibleChargePower", 1000); //1 kW
setState("sun2000.0.inverter.0.control.battery.forcibleChargeOrDischargeSettingMode", 1); // 0=Dauer 1=SOC
setState("sun2000.0.inverter.0.control.battery.targetSOC", 90); //bis 90%
setState("sun2000.0.inverter.0.control.battery.forcibleChargeOrDischarge", 1); // 0=Stop 1=Charge 2=Discharge
```

und 1-2 Minuten warten....dann sollte der Speicher aus dem Netz geladen werden.

mit 
```
setState("sun2000.0.inverter.0.control.battery.forcibleChargeOrDischarge", 0); // 0=Stop 1=Charge 2=Discharge
```
kann der Ladevorgang vorzeitig (also bis der targetSOC erreicht ist) beendet werden.

