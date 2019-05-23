# Architectuur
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

# Software
Zorg ervoor dat gradle goed is geconfigureerd. Kijk hiervoor op de [wiki van geoide5](https://github.com/IDgis/geoide5/wiki/Ontwikkelen#gradle).

# Configuratie

# Starten

De volgende taken zijn relevant bij het werken met Geoide-commons onder Gradle:

- ``gradlew clean``: voert een "clean" uit op het hoofdproject en alle deelprojecten.
- ``gradlew build``: bouwt alle projecten waar wijzigingen in gedetecteerd worden. Na een clean worden alle projecten opnieuw gebouwd.
- ``gradlew uploadArtifacts``: publiceert alle artifacts van de (deel-)projecten naar Nexus. Wanneer de algemene instructies voor het inrichten van de Gradle omgeving zijn opgevolgd beschikt Gradle over voldoende rechten om dit te kunnen doen.
- ``gradlew :geoide-app:run``: voert de Geoide app applicatie uit als onderdeel van de huidige build. Afsluiten met Ctrl-C.
- ``gradlew --continuous :geoide-viewer:runPlayBinary``: voert de Play applicatie uit in continuous mode. Wanneer er een wijziging wordt gedaan in één van de sourcefiles of in één van de dependencies wordt de applicatie gecompileerd en geherstart. Stoppen met Ctrl-D gevolgd door Enter.

De geoide-viewer module is bedoeld om nieuwe geoide-commons functionaliteit in een simpele viewer te kunnen testen. 
Om de viewer te kunnen starten moet er een geoide-server actief zijn. Voor het starten van de service is een gradle project gemaakt: `geoide-app`
Het commando “gradlew :geoide-app:run” start een geoide-service met de configuratie uit application.conf

In application.conf moet worden verwezen naar kaart- en layer- en servicesconfiguratie. Ofwel als een map op de harde schijf, ofwel als url verwijzigen naar een draaiende GeoideComposer instantie.

De viewer kan vervolgens gestart worden met:
```gradlew --continuous :geoide-viewer:runPlayBinary```

# Releasen

Er wordt nog niet voorzien in een automatische releaseprocedure, het versienummer van Geoide commons is voor handmatig releasen echter te bewerken door deze in de ``build.gradle`` op het hoofdniveau aan te passen. Verdere aanpassingen zijn niet nodig. Voer vervolgens het commando ``gradlew clean uploadArtifacts`` uit om de applicatie te deployen naar Nexus. SNAPSHOT versie worden in Nexus overschreven een release versie (zonder SNAPSHOT) kan maar één keer naar Nexus worden geschreven. 
Bij een nieuwe (niet snapshot release) moet er handmatig in GitHub een nieuwe release gemaakt worden.

