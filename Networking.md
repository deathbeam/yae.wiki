**IMPORTANT** To use networking in your game, you must include `network` plugin into `non.cfg`.

In Non we implemented networking engine based on KryoNet.

KryoNet is a Java library that provides a clean and simple API for efficient TCP and UDP client/server network communication using NIO.

## Table of Contents ##

  * [Running a server](#running-a-server)
  * [Connecting a client](#connecting-a-client)
  * [Sending and receiving data](#sending-and-receiving-data)
    * [Sending data](#sending-data)
    * [Receiving data](#receiving-data)
  * [TCP and UDP](#tcp-and-udp)
  * [LAN server discovery](#lan-server-discovery)

## Running a server ##

This code starts a server on TCP port 54555 and UDP port 54777:

```javascript
// JavaScript
server = network.server();
server.bind(54555, 54777);
```

```lua
-- Lua
server = network:server()
server:bind(54555, 54777)
```

## Connecting a client ##

This code connects to a server running on TCP port 54555 and UDP port 54777:

```javascript
// JavaScript
client = network.client();
client.connect(5000, "192.168.0.4", 54555, 54777);
```

```lua
-- Lua
client = network:client()
client:connect(5000, "192.168.0.4", 54555, 54777)
```

In this example, the `connect` method blocks for a maximum of 5000 milliseconds. If it times out or connecting otherwise fails, an exception is thrown (handling not shown).

## Sending and receiving data ##

### Sending data ###

We can easily send data with TCP like this (we will use Non buffer for easily manipulating byte array data):

```javascript
// JavaScript
buffer = non.buffer();
buffer.writeString("Hello World");
client.sendTCP(buffer.read());
```

```lua
-- Lua
var buffer = non:buffer()
buffer:writeString("Hello World")
client:sendTCP(buffer:read())
```

### Receiving data ###

We need to add listener first(again, we will use Non Buffer to decode byte array):

```javascript
// JavaScript
network.connected = function(connection, data) {
    var buffer = non.buffer(data);
    non.log("Networking", buffer.readString());
}
```

```lua
-- Lua
network.connected = function(connection, data)
    local buffer = non:buffer(data)
    non:log("Networking", buffer:readString())
end
```

To receive data, we must start listening thread:

```javascript
// JavaScript
server.start();
client.start();
```

```lua
-- Lua
server:start()
client:start()
```

## TCP and UDP ##

KryoNet always uses a TCP port. This allows the framework to easily perform reliable communication and have a stateful connection. KryoNet can optionally use a UDP port in addition to the TCP port. While both ports can be used simultaneously, it is not recommended to send an huge amount of data on both at the same time because the two protocols can [affect each other](http://www.isoc.org/INET97/proceedings/F3/F3_1.HTM).

TCP is reliable, meaning objects sent are sure to arrive at their destination eventually. UDP is faster but unreliable, meaning an object sent may never be delivered. Because it is faster, UDP is typically used when many updates are being sent and it doesn't matter if an update is missed.

Note that KryoNet does not currently implement any extra features for UDP, such as reliability or flow control. It is left to the application to make proper use of the UDP connection.

## LAN server discovery ##

In this code we will broadcast a UDP message on the LAN to discover any servers running:

```javascript
// JavaScript
address = client.discoverHost(54777, 5000);
```

```lua
-- Lua
address = client:discoverHost(54777, 5000)
```

This will print the address of the first server found running on UDP port 54777. The call will block for up to 5000 milliseconds, waiting for a response.