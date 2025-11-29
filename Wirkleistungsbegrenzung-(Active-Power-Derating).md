
## Wirkleistungsbegrenzung (Active Power Derating)
<p data-start="360" data-end="555">Huawei-Wechselrichter der Serie <strong data-start="392" data-end="403">SUN2000</strong> erlauben es, die maximale Einspeiseleistung dynamisch zu begrenzen.<br data-start="471" data-end="474">
Der ioBroker-Adapter stellt diese Funktion über die folgenden Datenpunkte bereit:</p>
<ul data-start="557" data-end="873">
<li data-start="557" data-end="689">
<p data-start="559" data-end="689"><strong data-start="559" data-end="633"><code data-start="561" data-end="631">sun2000.0.inverter.0.control.grid.scheduling.FixedActivePowerDerated</code></strong><br data-start="633" data-end="636">
→ Setzt eine <em data-start="651" data-end="661">absolute</em> Leistungsbegrenzung in Watt</p>
</li>
<li data-start="691" data-end="873">
<p data-start="693" data-end="873"><strong data-start="693" data-end="773"><code data-start="695" data-end="771">sun2000.0.inverter.0.control.grid.scheduling.activePowerPercentageDerating</code></strong><br data-start="773" data-end="776">
→ Setzt eine <em data-start="791" data-end="804">prozentuale</em> Leistungsbegrenzung relativ zur installierten Wechselrichterleistung</p>
</li>
</ul>
<p data-start="875" data-end="1007">Beide Modi greifen direkt in die Regelung des Wechselrichters ein und bestimmen, wie viel AC-Leistung maximal abgegeben werden darf.</p>
<hr data-start="1009" data-end="1012">
<h2 data-start="1014" data-end="1056"><strong data-start="1017" data-end="1056">1. Feste Leistungsbegrenzung (Watt)</strong></h2>
<p data-start="1057" data-end="1145"><strong data-start="1057" data-end="1072">Datenpunkt:</strong><br data-start="1072" data-end="1075">
<code data-start="1075" data-end="1145">sun2000.0.inverter.0.control.grid.scheduling.FixedActivePowerDerated</code></p>
<h3 data-start="1147" data-end="1167"><strong data-start="1151" data-end="1167">Beschreibung</strong></h3>
<p data-start="1168" data-end="1248">Hierüber wird eine <strong data-start="1187" data-end="1235">absolute Obergrenze der Wirkleistung in Watt</strong> eingestellt.</p>
<p data-start="1250" data-end="1260">Beispiele:</p>
<ul data-start="1262" data-end="1433">
<li data-start="1262" data-end="1320">
<p data-start="1264" data-end="1320"><code data-start="1264" data-end="1270">5000</code> → Einspeisung wird auf maximal 5.000 W begrenzt</p>
</li>
<li data-start="1321" data-end="1372">
<p data-start="1323" data-end="1372"><code data-start="1323" data-end="1329">1200</code> → Einspeisung wird auf 1.200 W gedeckelt</p>
</li>
<li data-start="1373" data-end="1433">
<p data-start="1375" data-end="1433"><code data-start="1375" data-end="1378">0</code> → vollständiges Leistungs-Derating (keine Einspeisung)</p>
</li>
</ul>
<h3 data-start="1435" data-end="1463"><strong data-start="1439" data-end="1463">Typische Anwendungen</strong></h3>
<ul data-start="1464" data-end="1675">
<li data-start="1464" data-end="1533">
<p data-start="1466" data-end="1533">gesetzlich vorgeschriebene Einspeisebegrenzung (z. B. 70 %-Regel)</p>
</li>
<li data-start="1534" data-end="1571">
<p data-start="1536" data-end="1571">Kombination mit Batteriespeichern</p>
</li>
<li data-start="1572" data-end="1627">
<p data-start="1574" data-end="1627">dynamische Steuerung bei Eigenverbrauchsoptimierung</p>
</li>
<li data-start="1628" data-end="1675">
<p data-start="1630" data-end="1675">Lastmanagement bei schwacher Hausinstallation</p>
</li>
</ul>
<h3 data-start="1677" data-end="1693"><strong data-start="1681" data-end="1693">Hinweise</strong></h3>
<ul data-start="1694" data-end="1965">
<li data-start="1694" data-end="1754">
<p data-start="1696" data-end="1754">Der Wert wird <em data-start="1710" data-end="1718">sofort</em> an den Wechselrichter übertragen.</p>
</li>
<li data-start="1755" data-end="1860">
<p data-start="1757" data-end="1860">Diese Einstellung ist priorisiert gegenüber der Prozentregelung, wenn beide gleichzeitig aktiv wären.</p>
</li>
<li data-start="1861" data-end="1965">
<p data-start="1863" data-end="1965">Die interne Regelung des SUN2000 sorgt für eine sanfte Leistungsreduzierung ohne harte Schaltvorgänge.</p>
</li>
</ul>
<hr data-start="1967" data-end="1970">
<h2 data-start="1972" data-end="2017"><strong data-start="1975" data-end="2017">2. Prozentuale Leistungsbegrenzung (%)</strong></h2>
<p data-start="2018" data-end="2112"><strong data-start="2018" data-end="2033">Datenpunkt:</strong><br data-start="2033" data-end="2036">
<code data-start="2036" data-end="2112">sun2000.0.inverter.0.control.grid.scheduling.activePowerPercentageDerating</code></p>
<h3 data-start="2114" data-end="2134"><strong data-start="2118" data-end="2134">Beschreibung</strong></h3>
<p data-start="2135" data-end="2223">Stellt eine <strong data-start="2147" data-end="2218">prozentuale Begrenzung relativ zur Nennleistung des Wechselrichters</strong> ein.</p>
<p data-start="2225" data-end="2258">Beispiel für einen SUN2000-10KTL:</p>
<ul data-start="2260" data-end="2460">
<li data-start="2260" data-end="2302">
<p data-start="2262" data-end="2302"><code data-start="2262" data-end="2267">100</code> → 100 % = volle 10.000 W möglich</p>
</li>
<li data-start="2303" data-end="2346">
<p data-start="2305" data-end="2346"><code data-start="2305" data-end="2309">70</code> → 70 % = 7.000 W maximale Leistung</p>
</li>
<li data-start="2347" data-end="2390">
<p data-start="2349" data-end="2390"><code data-start="2349" data-end="2353">50</code> → 50 % = 5.000 W maximale Leistung</p>
</li>
<li data-start="2391" data-end="2460">
<p data-start="2393" data-end="2460"><code data-start="2393" data-end="2396">0</code> → keine Leistung (praktisch gleiche Wirkung wie 0 W Begrenzung)</p>
</li>
</ul>
<h3 data-start="2462" data-end="2490"><strong data-start="2466" data-end="2490">Typische Anwendungen</strong></h3>
<ul data-start="2491" data-end="2654">
<li data-start="2491" data-end="2537">
<p data-start="2493" data-end="2537">klassische 70 %-Regel (fix oder dynamisch)</p>
</li>
<li data-start="2538" data-end="2575">
<p data-start="2540" data-end="2575">Integration in Smart-Grid-Signale</p>
</li>
<li data-start="2576" data-end="2610">
<p data-start="2578" data-end="2610">Drosselung bei Netzüberlastung</p>
</li>
<li data-start="2611" data-end="2654">
<p data-start="2613" data-end="2654">saisonale Anpassung (z. B. Sommer/Winter)</p>
</li>
</ul>
<hr data-start="2656" data-end="2659">
<h2 data-start="2661" data-end="2714"><strong data-start="2664" data-end="2714">Wie wirken die Begrenzungen im Wechselrichter?</strong></h2>
<p data-start="2716" data-end="2757">Huawei priorisiert die Befehle wie folgt:</p>
<ol data-start="2759" data-end="2952">
<li data-start="2759" data-end="2800">
<p data-start="2762" data-end="2800"><strong data-start="2762" data-end="2798">Feste Leistungsbegrenzung (Watt)</strong></p>
</li>
<li data-start="2801" data-end="2845">
<p data-start="2804" data-end="2845"><strong data-start="2804" data-end="2843">Prozentuale Leistungsbegrenzung (%)</strong></p>
</li>
<li data-start="2846" data-end="2884">
<p data-start="2849" data-end="2884">interne/optimiererbezogene Limits</p>
</li>
<li data-start="2885" data-end="2952">
<p data-start="2888" data-end="2952">tatsächliche PV-Erzeugung (kann nie höher als produziert werden)</p>
</li>
</ol>
<p data-start="2954" data-end="3067">Der Wechselrichter regelt die AC-Ausgabe kontinuierlich herab, sodass keine Schaltspitzen oder Flicker auftreten.</p>
<hr data-start="3069" data-end="3072">
<h2 data-start="3074" data-end="3116"><strong data-start="3077" data-end="3116">Implementierung im ioBroker-Adapter</strong></h2>
<p data-start="3118" data-end="3244">Die Werte werden per Modbus/TCP oder SmartLogger-API (je nach Modell) an den SUN2000 gesendet.<br data-start="3212" data-end="3215">
Nach dem Setzen eines Wertes:</p>
<ul data-start="3246" data-end="3461">
<li data-start="3246" data-end="3291">
<p data-start="3248" data-end="3291">prüft der Adapter, ob der Wert gültig ist</p>
</li>
<li data-start="3292" data-end="3347">
<p data-start="3294" data-end="3347">sendet die gültige Begrenzung an den Wechselrichter</p>
</li>
<li data-start="3348" data-end="3399">
<p data-start="3350" data-end="3399">schreibt den bestätigten Wert zurück in den DPS</p>
</li>
<li data-start="3400" data-end="3461">
<p data-start="3402" data-end="3461">visualisiert die aktive Begrenzung im Bereich <code data-start="3448" data-end="3461">collected.*</code></p>
</li>
</ul>
<h3 data-start="3463" data-end="3489">Lese-/Schreibverhalten</h3>
<ul data-start="3490" data-end="3648">
<li data-start="3490" data-end="3535">
<p data-start="3492" data-end="3535">Schreiben muss mit <strong data-start="3511" data-end="3524">ack=false</strong> erfolgen</p>
</li>
<li data-start="3536" data-end="3648">
<p data-start="3538" data-end="3648">Der Wechselrichter sendet die aktive Begrenzung nicht immer sofort zurück → Adapter synchronisiert automatisch</p>
</li>
</ul>
<hr data-start="3650" data-end="3653">
<h2 data-start="3655" data-end="3680"><strong data-start="3658" data-end="3680">Beispiel-Szenarien</strong></h2>
<h3 data-start="3682" data-end="3732"><strong data-start="3686" data-end="3732">1. 70 %-Regel statisch (Prozentbegrenzung)</strong></h3>
<pre class="overflow-visible!" data-start="3733" data-end="3779"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"></div></pre><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div><pre class="overflow-visible!" data-start="3733" data-end="3779"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>activePowerPercentageDerating = 70
</span></span></code></div></div></pre>
<h3 data-start="3781" data-end="3843"><strong data-start="3785" data-end="3843">2. Einspeisebegrenzung auf 2 kW (absolute Limitierung)</strong></h3>
<pre class="overflow-visible!" data-start="3844" data-end="3886"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"></div></pre><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div><pre class="overflow-visible!" data-start="3844" data-end="3886"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>FixedActivePowerDerated = 2000
</span></span></code></div></div></pre>
<h3 data-start="3888" data-end="3974"><strong data-start="3892" data-end="3974">3. Dynamische Regelung via Smart-Meter (z. B. negative Netzleistung vermeiden)</strong></h3>
<p data-start="3975" data-end="3985">Im Skript:</p>
<pre class="overflow-visible!" data-start="3986" data-end="4216"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"></div></pre><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div><pre class="overflow-visible!" data-start="3986" data-end="4216"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-javascript"><span><span><span class="hljs-keyword">if</span></span><span> (gridPower &lt; </span><span><span class="hljs-number">0</span></span><span>) {
    </span><span><span class="hljs-title function_">setState</span></span><span>(</span><span><span class="hljs-string">"sun2000.0.inverter.0.control.grid.scheduling.FixedActivePowerDerated"</span></span><span>, </span><span><span class="hljs-number">0</span></span><span>);
} </span><span><span class="hljs-keyword">else</span></span><span> {
    </span><span><span class="hljs-title function_">setState</span></span><span>(</span><span><span class="hljs-string">"sun2000.0.inverter.0.control.grid.scheduling.FixedActivePowerDerated"</span></span><span>, </span><span><span class="hljs-number">8000</span></span><span>);
}
</span></span></code></div></div></pre>
<hr data-start="4218" data-end="4221">
<h2 data-start="4223" data-end="4250"><strong data-start="4226" data-end="4250">Hinweise zur Nutzung</strong></h2>
<ul data-start="4251" data-end="4570">
<li data-start="4251" data-end="4359">
<p data-start="4253" data-end="4359">Einige SUN2000-Modelle benötigen <em data-start="4286" data-end="4303">Installer-Modus</em> oder <em data-start="4309" data-end="4328">SmartLogger-Modus</em>, um Limits setzen zu können.</p>
</li>
<li data-start="4360" data-end="4487">
<p data-start="4362" data-end="4487">Bei Batteriebetrieb kann der Wechselrichter die Leistung automatisch anpassen — Begrenzungen gelten dann nur für AC-Abgabe.</p>
</li>
<li data-start="4488" data-end="4570">
<p data-start="4490" data-end="4570">WR-Firmwareversionen können unterschiedliche Minimal- und Maximalwerte besitzen.</p>
</li>
</ul>
<hr data-start="4572" data-end="4575">
<h1 data-start="4577" data-end="4588"><strong data-start="4579" data-end="4588">Fazit</strong></h1>
<p data-start="4590" data-end="4703">Die beiden Datenpunkte des ioBroker-Adapters ermöglichen eine leistungsfähige Steuerung der AC-Einspeiseleistung:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Datenpunkt | Art der Begrenzung | Use-Case
-- | -- | --
FixedActivePowerDerated | absolute Watt-Grenze | Smart-Meter-Steuerung, Lastmanagement
activePowerPercentageDerating | relative Prozent-Grenze | Gesetzliche PV-Drosselungen, Grid-Regeln

</div></div>Beide zusammen erlauben eine vollständige Integration in Smart-Home-Logik, Demand-Response-Systeme und Energiemanagement.<!--EndFragment-->
</body>
</html>