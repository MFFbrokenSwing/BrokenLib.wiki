## Network wrapper

BrokenLib provides you a wrapper for the network under the name ``BrokenLibNetwork``. To use it, just instanciate it : 
```java
BrokenLibNetwork network = new BrokenLibNetwork("channel_name");
```

And register packets on it using ``BrokenLibNetwork#registerPacket(Class<IPacket> packet)``.
```java
network.registerPacket(MyPacket.class);
```

## Packets

To create a packet, you have to implement the interface ``IPacket``. This packet allows the both syntaxes : 
```java
new MyPacket().sendUsing(network).toDimension(0);
network.send(new MyPacket()).toDimension(0);
```