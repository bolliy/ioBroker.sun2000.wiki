der sun2000 Adapter verfügt über 3 Intervalle (high, mediun und low). Die Real-time Daten werden immer im eingestellten Intervall (high Intervall) gelesen. Die anderen Intervalle werden in Abhängigkeit zum eingestellten Intervall berechnet. Es werden werden nur so viel Daten gelesen bis der Verarbeitungszeitpunkt des high Intervalls wieder einsetzt. So divergieren über die Laufzeit der Lesezeitpunkt der Daten, da außer im high Intervall nicht alle Daten gelesen werden können. Im Mittel hat man aber so eine schnelle aber auch über die vielen Daten aktuelles Abbild der States.

Und dann gibt es noch statische Datenpunkte (States) zb. im info Pfad, die werden nur einmal gelesen.

