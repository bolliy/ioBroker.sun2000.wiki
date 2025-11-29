(KI generiert)
<h1>Externe Leistungsquelle (<code>externalPower</code>) &amp; täglicher externer Ertrag (<code>dailyExternalYield</code>)</h1>
<p>Der Adapter <strong>ioBroker.sun2000</strong> unterstützt seit Version 2.3.x die Möglichkeit, <strong>externe Erzeugerleistungen</strong> in die Energieberechnungen einzubeziehen. Damit können zusätzliche Energiequellen wie Balkonkraftwerke oder weitere Wechselrichter korrekt in die Gesamtverbrauchs- und Ertragsstatistik integriert werden.</p>
<p>Diese Seite beschreibt:</p>
<ul>
<li>
<p>den Zweck der States</p>
</li>
<li>
<p>wie Werte berechnet werden</p>
</li>
<li>
<p>wie <code>externalPower</code> korrekt gesetzt wird</p>
</li>
<li>
<p>wie <code>dailyExternalYield</code> entsteht</p>
</li>
<li>
<p>Beispiel-Skripte &amp; Blockly</p>
</li>
<li>
<p>typische Anwendungsszenarien</p>
</li>
</ul>
<hr>
<h2>Übersicht</h2>
<p>Huawei-Wechselrichter erfassen nur die Leistung ihrer eigenen PV-Strings. Viele Anwender haben jedoch zusätzliche Erzeuger, z. B.:</p>
<ul>
<li>
<p>Balkonkraftwerke (Hoymiles, Deye, Growatt …)</p>
</li>
<li>
<p>Zweite/weitere Wechselrichter</p>
</li>
<li>
<p>DC-Laderegler</p>
</li>
<li>
<p>Mikrogeneratoren</p>
</li>
<li>
<p>Externe AC-Einspeiser</p>
</li>
</ul>
<p>Der Adapter bietet dafür folgende States:</p>

State | Typ | Beschreibung
-- | -- | --
sun2000.0.control.externalPower | writeable | Aktuelle externe Erzeugerleistung (W), vom Benutzer/Script gesetzt
sun2000.0.collected.externalPower | read-only | Historisierbare Spiegelung der externen Leistung
sun2000.0.collected.dailyExternalYield | read-only | Tagesertrag der externen Quelle (Wh/kWh), automatisch berechnet


<hr>
<h1>Funktionsweise</h1>
<p>Der Adapter behandelt <code>externalPower</code> wie eine <strong>zusätzliche Einspeisequelle</strong>.<br>
Die externe Leistung wird:</p>
<ol>
<li>
<p>in die Hausverbrauchsberechnung integriert</p>
</li>
<li>
<p>historisiert</p>
</li>
<li>
<p>in einen Tagesertrag umgerechnet</p>
</li>
<li>
<p>in Visualisierungen einbindbar</p>
</li>
</ol>
<hr>
<h2>Energiefluss-Diagramm (Platzhalter)</h2>
<p>Falls du das generierte Diagramm verwenden möchtest:</p>
<pre><code>[PV Module] --&gt; [Huawei Wechselrichter] --&gt; [Netzfluss / houseConsumption]
                                        /
                                 (externe Leistung)
                         --&gt; externalPower --&gt; dailyExternalYield
</code></pre>
<p>(Füge hier dein Bild ein, z. B. <code>externalPower_diagram.png</code>.)</p>
<hr>
<h1><code>sun2000.0.control.externalPower</code></h1>
<h2>Bedeutung</h2>
<p>Mit diesem State wird dem Adapter die <strong>aktuelle Leistung einer externen Energiequelle</strong> mitgeteilt – typischerweise in Watt.</p>
<p>Typische Quellen:</p>
<ul>
<li>
<p>Balkonkraftwerk (Hoymiles, Deye, Growatt …)</p>
</li>
<li>
<p>Zweiter PV-Wechselrichter</p>
</li>
<li>
<p>Extern gemessene Einspeisung (Shelly, SmartMeter, Sonoff etc.)</p>
</li>
</ul>
<h2>Verarbeitung</h2>
<p>Der Adapter übernimmt den Wert und spiegelt ihn nach:</p>
<pre><code>sun2000.0.collected.externalPower
</code></pre>
<p>Dieser Wert:</p>
<ul>
<li>
<p>kann historisiert werden</p>
</li>
<li>
<p>fließt in Berechnungen ein</p>
</li>
<li>
<p>kann in Visualisierungen genutzt werden</p>
</li>
</ul>
<h2>Einfluss auf die Verbrauchsberechnung</h2>
<p>Formel:</p>
<pre><code>houseConsumption = collected.activePower 
                   - meter.activePower 
                   + externalPower
</code></pre>
<hr>
<h1><code>sun2000.0.collected.dailyExternalYield</code></h1>
<h2>Bedeutung</h2>
<p>Dies ist der <strong>tägliche Energieertrag</strong> der externen Quelle – also die aufsummierte Energie über den Tag.</p>
<p>Beispiel:</p>
<pre><code>500 W × 10 s = 5000 Ws = 1.39 Wh
</code></pre>
<p>Der Adapter rechnet über das eingestellte Abfrageintervall.</p>
<h2>Eigenschaften</h2>
<ul>
<li>
<p>Reset täglich um <strong>0:00 Uhr</strong></p>
</li>
<li>
<p>Synchron zur Adapter-Abfragefrequenz</p>
</li>
<li>
<p>Vergleichbar mit <code>dailyYield</code> der Huawei-PV</p>
</li>
</ul>
<hr>
<h1>Beispiel: JavaScript zum Setzen der externen Leistung</h1>
<h3>Beispiel 1: Shelly 1PM</h3>
<pre><code class="language-javascript">on({ id: 'shelly.0.device123.Power', change: 'any' }, (obj) =&gt; {
    let p = obj.state.val;
    if (p &lt; 0) p = 0;  // Sicherheit
    setState('sun2000.0.control.externalPower', p);
});
</code></pre>
<hr>
<h3>Beispiel 2: Hoymiles-Mikrowechselrichter</h3>
<pre><code class="language-javascript">on({ id: 'hm.0.inverter1.acpower', change: 'any' }, (obj) =&gt; {
    setState('sun2000.0.control.externalPower', obj.state.val);
});
</code></pre>
<hr>
<h1>Blockly-Beispiel</h1>
<p>Falls du den von mir erzeugten Blockly-Screenshot nutzen möchtest, kannst du ihn in die Wiki hochladen.</p>
<p>Das Blockly tut Folgendes:</p>
<ol>
<li>
<p>externe Leistung aus anderem Adapter lesen</p>
</li>
<li>
<p>Wert prüfen</p>
</li>
<li>
<p>in <code>sun2000.0.control.externalPower</code> schreiben</p>
</li>
</ol>
<p>Wichtig:</p>
<p>✔ Verwende <strong>"write state"</strong><br>
✘ Nicht "set state (ack=true)"</p>
<hr>
<h1>Typische Anwendungsszenarien</h1>
<h2>1) Balkonkraftwerk + Huawei-Wechselrichter</h2>
<ul>
<li>
<p>Balkonkraftwerk misst Leistung über Shelly/Sonoff</p>
</li>
<li>
<p>Leistung wird in <code>externalPower</code> übernommen</p>
</li>
<li>
<p>Tagesertrag erscheint in <code>dailyExternalYield</code></p>
</li>
</ul>
<h2>2) Zweiter PV-Wechselrichter</h2>
<p>Ein zweiter SMA, Deye, Growatt etc. im selben Haushalt:</p>
<ul>
<li>
<p>externe Leistung = Summe aus zweitem WR</p>
</li>
<li>
<p>vollständig integrierte Verbrauchsrechnung</p>
</li>
</ul>
<h2>3) Klein-Erzeuger / Off-Grid-Systeme</h2>
<p>DC-Laderegler, Insel-Wechselrichter usw.</p>
<hr>
<h1>Häufige Fehler &amp; Hinweise</h1>
<h3>❗ Wert wird nicht übernommen</h3>
<p>Du verwendest den falschen Blockly-Baustein → nutze „write state“.</p>
<h3>❗ dailyExternalYield ist zu niedrig</h3>
<p>Intervall zu groß → Abfragefrequenz erhöhen.</p>
<h3>❗ negative Werte</h3>
<p>Immer vorher filtern (<code>if &lt;0 → 0</code>).</p>
<hr>
<h1>Best Practices</h1>
<ul>
<li>
<p>externe Leistung stets <strong>positiv</strong> setzen</p>
</li>
<li>
<p>nur aktuelle Echtzeitleistung eintragen</p>
</li>
<li>
<p>Messquelle überwachen</p>
</li>
<li>
<p>externe Quellen ggf. summieren</p>
</li>
<li>
<p>für Diagramme <code>collected.externalPower</code> nutzen</p>
</li>
</ul>
<hr>
<h1>Fazit</h1>
<p>Mit <code>externalPower</code> und <code>dailyExternalYield</code> können beliebige zusätzliche Erzeuger vollständig in die Energiebilanz des ioBroker.sun2000-Adapters integriert werden.<br>
Das führt zu einer <strong>realistischen Gesamtverbrauchs- und Erzeugungsanalyse</strong>, auch bei komplexen Setups mit mehreren Wechselrichtern oder Balkonkraftwerken.</p>
<hr>
