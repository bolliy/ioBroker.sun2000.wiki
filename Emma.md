The EMMA is a device that manages energy in a home with a PV system. It can implement unified scheduling and management of home energy.

The adapter saves the recorded data in the same way as when reading the inverter directly. In addition, some status values ​​are stored in the path `sun2000.0.emma`

> [!NOTE]
> At least version **V100R024C00SPC101** must be installed on the Emma.
>

## sun2000 ioBroker Adapter connected emma via Modbus TCP/IP

By default, the function for connecting to a third-party management system via Modbus TCP is deactivated on the emma. 

## How to enable Modbus TCP on Emma

* [Connecting to the Emma via app with installer access](https://support.huawei.com/enterprise/en/doc/EDOC1100325377/c801ae67/connecting-to-the-smartassistant-on-the-app)

* Under `Services` > `Commissioning the device` in the `Settings` > `Communication configuration`
  * Modbus TCP connection: **Enable** 
  * TLS: **off** 
  * client IP address: **ioBroker ip Address**

## How to configure the sun2000 Adapter

The setting is made via the [configuration](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/configuration.md).

### tab: Main settings

#### Integration

* `Huawei Device Integration`: Select EMMA (default: SDongle)

#### Device Settings
* `address`: **Emma IP address**
* `port`: **502** 
* `modbusIds`: **0** (inverters are automatically detected) or input of the inverter Modbus IDs, separated by "," (max. 5 inverters)

## Links
[Emma User Manual](https://support.huawei.com/enterprise/en/doc/EDOC1100325377)

