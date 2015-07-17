Geoide commons is separated in two main applications: an extendable Play application and an extendable service. The applications communicate with each other using two Akka actor systems connected using Akka remoting. This separation ensures that the Play applications remain relatively lightweight containing mostly views, controllers and assets. 

[![Remote API architecture](https://raw.github.com/wiki/IDgis/geoide-commons/images/remote-api-architecture.png)](https://raw.github.com/wiki/IDgis/geoide-commons/images/remote-api-architecture.png)

Both applications share only the following modules:

- ``geoide-domain``: domain classes that serve as messages between the two, also containers interfaces for services that are accessed by the Play! application (the API).
- ``geoide-remote``: the remote transport facades that are used to transparently communicate with the services.
- ``geoide-util``: common utilities for dealing with conversions between different future/promise types and containing reactive streams utilities.

## Remote interface proxies

On the Play! side, the ``geoide-remote`` module provides proxy implementations of the API interfaces. These proxies are wired into the controllers using the Guice framework (which is the Play! DI framework of choice since 2.4). The proxies use a transport module, in this case an ``AkkaTransport`` to delegate method calls to a remote location and expose the return values in the form of a ``CompletableFuture``.

All calls to a method on a service interface are translated into a ``RemoteMethodCall`` instance, containing a reference to the interface and method that is being invoked as well as the argument list. The Akka transport is backed by an actor that sends the ``RemoteMethodCall`` to a remote actor and awaits the response.

## Remote method servers