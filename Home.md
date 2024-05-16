Welcome to the Wiki of the Huawei "sun2000 adapter" for ioBroker!

This adapter is designed to make the information and functions provided by Huawei solar inverters directly available in ioBroker via Modbus tcp. It was created using the information provided by Huawei [Modbus Interface Definitions](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/definitions.md)

## Getting Started

If you are just starting, the [connecting to the inverter](https://github.com/bolliy/ioBroker.sun2000/wiki/Connecting-to-the-inverter) must be established first.

The adapter can then be [configured](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/configuration.md). If a connection to the inverter(s) is established, the adapter writes the register data in the object path `sun2000.0.inverter`. A summary of all data is provided in the path `sun2000.0.collected`. The basis for [calculating](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/calculation.md) the derived data points discribe by the diagram.

You certainly want to visualize your energy production and consumption. Get inspired with [example visualizations](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/vis.md).

## Energy Control

Some countries have introduced regulations to restrict the sale of electricity to the grid. If you want to adjust the grid performance of your inverter, you can use the [Export Control](https://github.com/bolliy/ioBroker.sun2000/wiki/Begrenzung-Netzeinspeisung-(Export-Control)) of this integration.







