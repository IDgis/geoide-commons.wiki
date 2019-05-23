Het geoide-commons project bestaat uit play modules en aantal pure java modules:

`play modules:`
* geoide-core
* geoide-mapview
* geoide-print-service
* geoide-toc
* geoide-viewer

`pure java modules:`
* geoide-config
* geoide-document-cache
* geoide-domain
* geoide-http-client
* geoide-layer
* geoide-main
* geoide-map
* geoide-ogc-client
* geoide-print
* geoide-remote
* geoide-service
* geoide-util

#### Opzetten ontwikkel omgeving
Check de master branch uit vanuit gitHub in de lokale IDE (bijv Eclipse). Zie verder 
[Build- en releaseinstructies](https://github.com/IDgis/geoide-develop/wiki/Build--en-releaseinstructies) om het project te kunnen bouwen.

#### Testen in ontwikkel-omgeving

De geoide-viewer module is bedoeld om nieuwe geoide-commons functionaliteit in een simpele viewer te kunnen testen. 
Om de viewer te kunnen starten moet er een geoide-server actief zijn. Voor het starten van de service is een gradle project gemaakt: `geoide-app`
Het commando “gradlew :geoide-app:run” start een geoide-service met de configuratie uit application.conf

In application.conf moet worden verwezen naar kaart- en layer- en servicesconfiguratie. Ofwel als een map op de harde schijf, ofwel als url verwijzigen naar een draaiende GeoideComposer instantie.

De viewer kan vervolgens gestart worden met:
> gradlew --continuous :geoide-viewer:runPlayBinary
