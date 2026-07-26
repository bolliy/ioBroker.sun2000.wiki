Welcome to the Wiki of the Huawei `sun2000 adapter` for ioBroker!

> **Warning**
> Older SDongle will eventually freeze and become offline. In this case firmware **V200R022C10SPC126** is recommended for the sDongle.

> **Note**
> Further information on troubleshooting: <https://github.com/bolliy/ioBroker.sun2000/wiki/Fehlerprotokollierung-und-Fehlerbehebung-(troubleshooting)>

This adapter is designed to make the information and functions provided by Huawei solar inverters directly available in ioBroker via Modbus tcp. It was created using the information provided by Huawei [Modbus Interface Definitions](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/definitions.md)

## Getting Started

If you are just starting, the [connecting to the inverter](https://github.com/bolliy/ioBroker.sun2000/wiki/Connecting-to-the-inverter) must be established first.

The adapter can then be [configured](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/configuration.md). If a connection to the inverter(s) is established, the adapter writes the register data in the object path `sun2000.0.inverter`. A summary of all data is provided in the path `sun2000.0.collected`. The basis for [calculating](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/calculation.md) the derived data points is described by the diagram.

You certainly want to visualize your energy production and consumption. Get inspired with [example visualizations](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/vis.md).

This section describes how to integrate impressive yield or consumption [statistics](https://github.com/bolliy/ioBroker.sun2000/wiki/Statistk-(statistics)) data as charts into your visualization (VIS).

## Device Integrations

- Huawei [`Emma`](https://github.com/bolliy/ioBroker.sun2000/wiki/Emma): An energy management assistant that integrates monitoring, communication and energy management. Emma also exposes its own grid feed-in limitation and SmartGuard backup-power registers — see [Export Control](https://github.com/bolliy/ioBroker.sun2000/wiki/Begrenzung-Netzeinspeisung-(Export-Control)) below.
- Huawei [`SmartLogger`](https://github.com/bolliy/ioBroker.sun2000/wiki/SmartLogger): Monitors and manages the PV power system. The adapter saves the collected data in the same way as it does when reading out the inverter directly.

## Service

- [`modbus-proxy`](https://github.com/bolliy/ioBroker.sun2000/wiki/Modbus-Proxy): Third party devices such as wallbox, energy manager etc. can receive and send data even if the modbus interface of the inverter is already in use. In addition you can mirror the sun2000 data to another ioBroker instance.

## Energy Control

Some countries have introduced regulations to restrict the sale of electricity to the grid. If you want to adjust the grid feed-in power of your inverter, you can use the [Export Control](https://github.com/bolliy/ioBroker.sun2000/wiki/Begrenzung-Netzeinspeisung-(Export-Control)) of this adapter. This works both for classic SDongle installations and — since the Emma control registers were added — for systems that use an **Emma** instead, including the additional SmartGuard power-supply settings.

If your installation contains a battery, you should be interested in the following information:

- [`Battery charge control`](https://github.com/bolliy/ioBroker.sun2000/wiki/Battery-control): The battery charging mode of Huawei LUNA2000 batteries can be controlled. Here you can activate and deactivate the battery charging mode to "charging from grid". In addition, the charging capacity and charging power can be adjusted.
- [`Force charge discharge battery`](https://github.com/bolliy/ioBroker.sun2000/wiki/Erzwungenes-Laden-und-Entladen-der-Batterie-(Force-charge-discharge-battery)): Forced charge/discharge is usually used to test the battery connected to an inverter. Normally it is not recommended to perform forced charging/discharging.
- [`Time of Use Control`](https://github.com/bolliy/ioBroker.sun2000/wiki/Time-of-Use-control-(TOU)): Update the time-of-use (TOU) charge/discharge periods of a battery — available for both classic inverter installations and Emma-based systems.
- [`Surplus Power Control`](https://github.com/bolliy/ioBroker.sun2000/wiki/%C3%9Cberschuss-(surplus)): Calculate what proportion of your self-generated solar energy is available to supply the household — instead of being fed into the grid.

For further information, please feel free to take a look at the other wiki pages.

You think the adapter is great and would like to support my work. So I'm happy about [donation](https://www.paypal.com/donate/?hosted_button_id=ZTX3VP9LZBDCG).
