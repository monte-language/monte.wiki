Problem statement: **Networking is hard. How does Monte effectively provide networking primitives?**

The rules:

1. Networking is unsafe. Therefore, it must conform to the principle of least privilege.
1. Networking can block. However, Monte forbids blocking during turns. Therefore, all blocking networking must occur between turns, never during turns.

# Corbin's Strawman

What Corbin has been doing in Typhon and MT. Not anywhere close to sane, but usable.

Clients: Open connections with an unsafe function `connectTo(host, port)` which returns a Promise for a fount and drain.

Servers: Listen with `listenOn(port, handler)`. The `handler(fount, drain)` is called with a fount and drain on every incoming connection.

The fount is a source of incoming data. To read from it, call `to flowTo(drain)` and pass a user-crafted drain with a `to receive(data)` method. To close the connection, call `to stopFlowing()`.

The drain is a sink of outgoing data. To write to it, call `to receive(data)`.

## Problems

* Servers: Whether each incoming connection is afforded its own vat is undefined. Ideally vats would be cheap enough that a vat per connection would be possible.

# Endpoints

The API is as follows: There are two QPs, `server` and `client`. To make an endpoint, just pass a QL description to one of these QPs, and then call `to listen()` or `to connect()` to get a server or client object. From there, use drains and founts as with the strawman proposal.

Server:

    def handler(fount, drain):
        pass

    def serverEndpoint := server`tcp:port=80`
    server.listen(handler)

Client:

    def clientEndpoint := client`tcp:host=example.com:port=80`
    when (def p := client.connect()) ->
        def [fount, drain] = p

## Extensibility and Privilege

It should be possible to extend the possible endpoints listed on the QPs. A possible mechanism might go as follows:

    def monteExampleProtocol([=> port, => host, => key, => flyingMonkeys]):
        pass

    def extendedClient := client.withProtocol("mep", ["port", "host", "key", "flyingMonkeys"])

In order to contain privilege, the `client` and `server` endpoint generators should be considered to have all of the privileges necessary to generate clients and servers for all of their protocols, and should be attenuated as necessary to limit possible misdeeds.

    def noUDP := client.withoutProtocol("udp")
    def onlyUNIX := client.withOnlyProtocol("unix")

Further attenuation is possible on-demand, for example to only permit listening on a particular interface or connecting on a particular port, but should not be done through the endpoint objects; it's easy enough to do ad-hoc:

    def HTTPClientEndpoint(host):
        return client`tcp:host=$host:port=80`