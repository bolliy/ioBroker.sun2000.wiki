**Update von node**

Durch Änderungen am neuen js-controller werden die zukünftigen stable Versionen vom sun2000 Adapter nur noch **node 18.x** und höher unterstützt! 

Wer also noch iobroker mit node 16.x betreibt, sollte bald handeln.
Das node-update wurde nun unter iobroker deutlich vereinfacht. 

**Bitte unbedingt vorher ein Backup erstellen.**

Hierfür eignet sich am besten der Adapter Backit-up, dieser bietet euch die Möglichkeit den kompletten ioBroker zu sichern inklusive euren Skripten, Adaptern usw.

Consolen-Befehle:
```
iob stop             ## für iob fix muss iobroker gestoppt sein
iob fix
iob nodejs-update xx ## (mit xx eine GERADE Major Node.js version - Ungerade Versionen sind Entwicklerversionen)
sudo reboot

iob upgrade          ## bei Bedarf gleich alle Adapter mit aktualisieren
```
Siehe:
https://forum.iobroker.net/topic/69067/neuer-befehl-iob-nodejs-update

https://www.dev-metal.ch/?p=1362

https://www.iobroker.net/docu/index-400.htm?page_id=6936&lang=en