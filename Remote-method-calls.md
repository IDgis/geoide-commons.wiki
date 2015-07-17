Geoide commons is separated in two main applications: an extendable Play application and an extendable service. The applications communicate with each other using two Akka actor systems connected using Akka remoting. This separation ensures that the Play applications remain relatively lightweight containing mostly views, controllers and assets. 

[![Remote API architecture](https://raw.github.com/wiki/IDgis/geoide-commons/images/remote-api-architecture.png)](https://raw.github.com/wiki/IDgis/geoide-commons/images/remote-api-architecture.png)

Both applications share only the following modules:

- ``geoide-domain``: domain classes that serve as messages between the two, also containers interfaces for services that are accessed by the Play! application (the API).
- ``geoide-remote``: the remote transport facades that are used to transparently communicate with the services.
- ``geoide-util``: common utilities for dealing with conversions between different future/promise types and containing reactive streams utilities.

## Geoide API contraints

Service interfaces and implementations must follow the following rules in order to allow communication over the remote Akka link:

- All methods of API interfaces must return a java ``CompletableFuture``, even if the return type is void: in this case ``CompletableFuture<Void>`` is to be used.
- All types of arguments and return types of API methods must either be part of the domain, or part of the Java standard library (such as boxed types and collections).
- All concrete arguments and return values must either be serializable using standard Java serialization, or using configured Akka serializers (must be configured on both ends). The serializers must be part of the ``geoide-util`` module.

## Remote interface proxies

On the Play! side, the ``geoide-remote`` module provides proxy implementations of the API interfaces. These proxies are wired into the controllers using the Guice framework (which is the Play! DI framework of choice since 2.4). The proxies use a transport module, in this case an ``AkkaTransport`` to delegate method calls to a remote location and expose the return values in the form of a ``CompletableFuture``.

All calls to a method on a service interface are translated into a ``RemoteMethodCall`` instance, containing a reference to the interface and method that is being invoked as well as the argument list. The Akka transport is backed by an actor that sends the ``RemoteMethodCall`` to a remote actor and awaits the response.

## Remote method servers

The service process, which serves as the destination of ``RemoteMethodCall`` messages has an ``AkkaTransport`` that is backed by an actor that receives method calls and delegates the return values back to the sender in the form of messages.

On the service end a ``RemoteMethodServer`` instance delegates the incomming method calls to concrete components that implement the interfaces. The method server is configured using Spring with configuration included from the ``geoide-config-akka`` module and must expose the same interfaces that are present in the Play! application (taken from the domain).

Return values are sent back to the Play! application upon completion of the future that is returned by the service component. Exceptions are transported in a similar fashion.

## Streaming data

The ``AkkaTransport`` sends arguments and return values as Akka messages, which are subject to size limitations of Akka messages (by default the message cannot exceed 128 KiB in serialized form). Larger volumes of data, such as byte streams, must therefore be streamed to and from the server.

Geoide commons adopts the Reactive Streams specification for streaming large volumes of data. The specification is implemented using an Akka backing: a ``Publisher`` can be converted to an ``AkkaSerializablePublisher``, which is a Publisher implementation that is backed by an Akka actor. The reference to the actor backing the publisher can be transported over an Akka connection and communicated with from the remote end.

The ``AkkaTransport`` automcatically wraps Publishers in arguments and return values as a ``AkkaSerializablePublisher`` and exchanges the references to the backing actors. Using this mechanism, the Reactive Streams specification can be used transparently between two JVM's over a remote Akka connection.

## Special identify sequence diagram

[![Special identify sequence diagram](https://raw.github.com/wiki/IDgis/geoide-commons/images/special-identify.png)](https://raw.github.com/wiki/IDgis/geoide-commons/images/special-identify.png)