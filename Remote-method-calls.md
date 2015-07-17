Geoide commons is separated in two main applications: an extendable Play application and an extendable service. The applications communicate with each other using two Akka actor systems connected using Akka remoting. This separation ensures that the Play applications remain relatively lightweight containing mostly views, controllers and assets. 



[![Remote API architecture](https://raw.github.com/wiki/IDgis/geoide-commons/images/remote-api-architecture.png)](https://raw.github.com/wiki/IDgis/geoide-commons/images/remote-api-architecture.png)
