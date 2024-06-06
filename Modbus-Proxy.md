# Modbus Proxy

Enables the connection of multiple clients to a single Modbus interface of the sun2000 inverter. The Huawei Modbus server only allows a single connection and denies access to all other clients.

Third party device such as wallbox, energy manager etc. can receive data even if the modbus interface of inverter is already in use. In addition you can mirror the sun2000 data to another IoBroker instance.

The setting is made via the [configuration](https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/configuration.md) and the **Modbus-Proxy** tab:

* `active`: activate the mobus-proxy service (default: false)
* `ip address`: Modbus-proxy listening on (usually: 0.0.0.0)
* `TCP port`: Modbus-proxy TCP port (usually: 502)
* `advanced log`: Communication of register as JSON string

The IP address of the ioBroker host is entered in the configuration of the third-party device. The tcp port must correspond to the value of the Modbus proxy.



