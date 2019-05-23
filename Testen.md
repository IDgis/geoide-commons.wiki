# Testen in ontwikkel-omgeving

De geoide-viewer module is bedoeld om nieuwe geoide-commons functionaliteit in een simpele viewer te kunnen testen. 
Om de viewer te kunnen starten moet er een geoide-server actief zijn. Voor het starten van de service is een gradle project gemaakt: `geoide-app`
Het commando “gradlew :geoide-app:run” start een geoide-service met de configuratie uit application.conf

In application.conf moet worden verwezen naar kaart- en layer- en servicesconfiguratie. Ofwel als een map op de harde schijf, ofwel als url verwijzigen naar een draaiende GeoideComposer instantie.

De viewer kan vervolgens gestart worden met:
> gradlew --continuous :geoide-viewer:runPlayBinary