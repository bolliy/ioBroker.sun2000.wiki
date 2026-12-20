# AI agents and `sendTo help`

The adapter answers the message `help` with a description written for AI agents (e.g. KI-Assistent of Admin, pi-agent or an MCP server using `send_to`) and for script authors. An agent no longer has to guess the meaning of data points from object names.

The description is part of the adapter code, so it always matches the installed version. No extra server or port is used; the answer travels over the normal ioBroker message bus.

## Query

In the JavaScript adapter:

```javascript
sendTo('sun2000.0', 'help', {}, res => console.log(res.help));
```

Answer:

```json
{
  "help": "ioBroker.sun2000: reads Huawei SUN2000 inverters, ...",
  "commands": [{ "command": "help", "write": false }]
}
```

- `help`: text describing the data points, the writable data points and rules of behaviour ("How to act").
- `commands`: list of the `sendTo` commands. `write: true` means the command changes something, so an agent can ask the user first.

The instance announces the feature in `io-package.json` (`common.supportedMessages.help`), so an agent can tell from the instance object which instance it may ask.

## What the description contains

- the most important data points under `collected` (power in kW, energy in kWh, battery SOC) and `meter.derived.feed-inPower`, each with its sign convention
- the statistics JSONs under `statistics.*`
- the writable data points of the surplus regulation (`control.usableSurplus.*`, `control.externalPower`) with their value ranges
- rules for agents: write only on request, ask before changing anything, check ack and read the value back

## Limits

The description is deliberately short and covers only the most important data points. Device data points (strings, battery packs, alarms) and the control of battery working mode, feed-in limit, TOU time windows and EMMA are only mentioned. The rest of this wiki documents them in detail, and the description points here.

**Note:** data points under `control` change how the inverter and battery behave. An agent should only write them when the user explicitly asks.