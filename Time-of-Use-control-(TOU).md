
<h3>Time of Use (TOU) – Battery Charge/Discharge Time Windows</h3>
<p>Starting with this version, the adapter supports Huawei's <strong>Time of Use (TOU)</strong> feature. It lets you define fixed time windows during which the battery should either <strong>charge</strong> or <strong>discharge</strong> — useful, for example, with dynamic electricity tariffs (Tibber &amp; co.), when you want to charge from the grid during cheap hours.</p>
<p>The feature is available for <strong>both the EMMA and the SUN2000 inverter</strong> (with battery):</p>

Device | Modbus register | State
-- | -- | --
EMMA | 40004 | emma.control.battery.tou.chargeDischargeTimeWindows
SUN2000 inverter | 47255 | sun2000.<index>.control.battery.tou.chargeDischargeTimeWindows


<h4>Format</h4>
<p>Der State erwartet ein JSON-Array mit maximal <strong>14 Zeitfenstern</strong>:</p>
<pre><code class="language-json">[
  { "start": "00:00", "end": "06:00", "mode": "charge", "days": ["Mon","Tue","Wed","Thu","Fri"] },
  { "start": "17:00", "end": "20:00", "mode": "discharge", "days": ["Sat","Sun"] }
]
</code></pre>
<ul>
<li><code>start</code> / <code>end</code> — Uhrzeit im Format <code>HH:MM</code> (24h). <code>start</code> muss vor <code>end</code> liegen.</li>
<li><code>mode</code> — <code>"charge"</code> oder <code>"discharge"</code>.</li>
<li><code>days</code> — Wochentage <code>(Mon, Tue, Wed, Thu, Fri, Sat, Sun)</code>, englische Kürzel als auch Vollnamen ("Monday" etc.) werden akzeptiert.</li>
</ul>
<p>Intern wird dieses JSON in das von Huawei erwartete 43-Wort-Registerformat umgewandelt (1 Zählwort + 14 × 3 Worte pro Segment: Start-Minute, End-Minute, sowie ein gepacktes Byte mit Lade-/Entladeflag und Wochentags-Bitmaske).</p>
<h4>Neues Zeitfenster setzen</h4>
<p>Einfach ein neues JSON-Array (mit <code>ack: false</code>) in den State <code>tou.chargeDischargeTimeWindows</code> schreiben. Der Adapter prüft die Eingabe und schreibt nur bei gültigem Format ins Gerät:</p>
<ul>
<li>Ungültiges JSON, unzulässige Uhrzeiten, unbekannte Wochentagsnamen oder <code>start &gt;= end</code> → der Schreibvorgang wird abgelehnt, es erscheint <strong>eine</strong> Warnung im Log (keine Log-Flut bei wiederholt ungültigen Werten).</li>
<li>Bei Erfolg wird die Anzahl der übertragenen Segmente geloggt und der State bestätigt (<code>ack: true</code>).</li>
</ul>
<h4>Übertragung der Standard-TOU-Einstellung</h4>
<p>Steht der Arbeitsmodus <strong>nicht</strong> auf <code>5</code> und ist die Adapter-Einstellung „Standard-TOU übertragen" in der Adapterkonfiguration aktiviert, schreibt der Adapter beim ersten Start automatisch ein Standard-Zeitfenster (24h laden, alle Tage), damit auf einfache Weise über den Arbeitsmodus der Netzladevorgang eingeleitet werden kann. (<a href="https://github.com/bolliy/ioBroker.sun2000/wiki/Battery-control#laden-des-speichers-%C3%BCber-dynamische-stromtarife">siehe Battery control – Laden des Speichers über dynamische Stromtarife</a>)</p>
<h4>Hinweise / Einschränkungen</h4>
<ul>
<li>Maximal 14 Zeitfenster pro Gerät.</li>
<li>Überlappende Zeitfenster werden <strong>nicht</strong> validiert – sie werden unverändert übertragen; die Auflösung überlappender Fenster übernimmt die Huawei-Firmware selbst.</li>
<li>EMMA und jeder einzelne SUN2000-Wechselrichter haben jeweils <strong>ihren eigenen</strong> TOU-State/Register – beim Einsatz einer EMMA werden die Einstellungen an den Wechselrichtern u. U. von der Einstellung der EMMA überlagert.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Time of Use (TOU) Feature

This document contains the documentation for the **Time of Use (TOU)** feature in two versions:

- [[Wiki (English)](https://claude.ai/chat/b60e8437-5e4d-4fb6-9aea-c1c0bf6d5c63#wiki-english)](#wiki-english)
- [[Forum (Deutsch)](https://claude.ai/chat/b60e8437-5e4d-4fb6-9aea-c1c0bf6d5c63#forum-deutsch)](#forum-deutsch)

---

## Wiki (English)

### Time of Use (TOU) – Battery Charge/Discharge Time Windows

Starting with this version, the adapter supports Huawei's **Time of Use (TOU)** feature. It lets you define fixed time windows during which the battery should either **charge** or **discharge** — useful, for example, with dynamic electricity tariffs (Tibber & co.), when you want to charge from the grid during cheap hours.

The feature is available for **both the EMMA and the SUN2000 inverter** (with battery):

| Device | Modbus register | State |
|---|---|---|
| EMMA | `40004` | `emma.control.battery.tou.chargeDischargeTimeWindows` |
| SUN2000 inverter | `47255` | `sun2000.<index>.control.battery.tou.chargeDischargeTimeWindows` |

#### Format

The state accepts a JSON array with up to **14 time windows**:

```json
[
  { "start": "00:00", "end": "06:00", "mode": "charge", "days": ["Mon","Tue","Wed","Thu","Fri"] },
  { "start": "17:00", "end": "20:00", "mode": "discharge", "days": ["Sat","Sun"] }
]
```

- `start` / `end` — time in `HH:MM` format (24h). `start` must be before `end`.
- `mode` — `"charge"` or `"discharge"`.
- `days` — weekdays `(Mon, Tue, Wed, Thu, Fri, Sat, Sun)`; both short and full names ("Monday" etc.) are accepted.

Internally, this JSON is converted into the 43-word register format expected by Huawei (1 count word + 14 × 3 words per segment: start minute, end minute, and one packed byte containing the charge/discharge flag and the weekday bitmask).

#### Setting a new time window

Simply write a new JSON array (with `ack: false`) to the `tou.chargeDischargeTimeWindows` state. The adapter validates the input and only writes to the device if the format is valid:

- Invalid JSON, out-of-range times, unknown weekday names, or `start >= end` → the write is rejected and a single warning is logged (repeated invalid values do not flood the log).
- On success, the number of transferred segments is logged and the state is acknowledged (`ack: true`).

#### Transferring the default TOU setting

If the working mode is **not** set to `5` and the "transfer default TOU" option is enabled in the adapter configuration, the adapter automatically writes a default time window (charging, 24h, every day) on first startup. This makes it easy to initiate grid charging simply via the working mode — see [[Battery control – charging the storage system via dynamic electricity tariffs](https://github.com/bolliy/ioBroker.sun2000/wiki/Battery-control#laden-des-speichers-%C3%BCber-dynamische-stromtarife)](https://github.com/bolliy/ioBroker.sun2000/wiki/Battery-control#laden-des-speichers-%C3%BCber-dynamische-stromtarife) for details.

#### Notes / limitations

- Maximum of 14 time windows per device.
- Overlapping time windows are **not** validated — they are transferred as-is; resolving overlapping windows is handled by Huawei's own firmware.
- EMMA and each SUN2000 inverter each have **their own** TOU state/register — when an EMMA is used, the settings on the inverters may be overridden by the EMMA's setting.

