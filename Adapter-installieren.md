Vorzugsweise den Adapter über das [[ioBroker Repository stable|https://www.iobroker.net/#de/adapters]] installieren, damit eine getestete Version in ioBroker eingespielt wird.

## Installationsquellen:
* **gitHub**: Entwickler-Version, also was gerade programmiert wird. Adapter könnte ggf. abstürzen!
* **ioBroker Repository beta** oder **npm**: Beta-Version. Also die Version, die gerade im [[Forum|https://forum.iobroker.net/topic/71768/test-adapter-sun2000-v0-1-x-huawei-wechselrichter]] getestet wird.
* **ioBroker Repository stable** - wenn die Beta-Version für gut befunden wurde.

**Hinweis**: Bitte nur über gitHub installieren, sofern man explizit dazu aufgefordert wird!

Die NPM Installation erfolgt über den **Expertenmodus**. Danach auf die „**Krakenkatze**“ klicken und dann „**VON NPM**“ den Adapter installieren.



[[https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/images/expertenmodus.png|Expertenmodus]]

[[https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/images/cat.png|Krakenkatze]]

[[https://github.com/bolliy/ioBroker.sun2000/blob/main/docs/images/npm.png|npm]]

## Repositories

In sogenannten Repositories wird die Verfügbarkeit eines Adapters gelistet. Im Standard werden zwei verschiedene Adapter-Listen (Repositories) vom ioBroker-Team angeboten:

    stable (früher auch default genannt) - und hier bereitgestellt: https://download.iobroker.net/sources-dist.json

    beta (auch latest genannt) - wird täglich aktualisiert und hier bereitgestellt: https://download.iobroker.net/sources-dist-latest.json

Die Aktualisierung des beta-Repository findet 2x täglich automatisiert statt (02:00 und 14:00 Uhr UTC). 
Nach spätestens 12 Stunden wird die letzte auf npm zur Verfügung stehende Version (mit latest Tag) ins beta Repository aufgenommen.

## Umstellen auf das Beta-Repository

Um einen Beta-Adapter einrichten zu können, müssen in der Systemeinstellungen von ioBroker das Installations-Repository auf beta umgestellt werden. 
Zu den Repositories gelangt man über den **Expertenmodus**. Nach der Umstellung des Repository erscheint dann bei der Adaptersuche ein Warnhinweis. 



