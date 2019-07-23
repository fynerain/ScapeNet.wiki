## Sending & Receiving Packets

Now we will proceed to sending packets, both from the server to the client, and the client to the server.
This will follow using a default packet type, known as the **TestPacket**, its structure allows it to hold a single string.

First, there are a number of default packet types (we will cover how to create new ones in the following page), they are as follows:

- Test Packet
- Connection Packet
- Instantiate Packet
- Delete Packet
- PositionRotation Packet
- OnConnect Packet

Each of the above packets are internally used by the library, and so should mostly be ignored (but they can be manually sent if needed, or desired). There are no 'receivers' for a test packet by default on either the client or server, but it's type has already been defined and been registered internally.


## Sending Packets
Let's send a test packet to the server from the client:

    TestPacket packet = new TestPacket("Test");
    packet.testString = "I am the client!";
    client.SendPacketToServer(packet);

If you wanted to do the reverse (eg, server to client) the following would be written:

    TestPacket packet = new TestPacket("Test");
    packet.testString = "I am the server!";
    server.SendPacketToAll(packet, -1);

All packets take in a string within their respective constructors. This string is the **packet identifier**, and it is used to name the packet. This name is used when receiving packets. Notice the (-1) specified when sending a packet from the server to a client, this is the player id associated with the sender (Only used in the Unity variants), a value of -1 is used when there is no forwarding from an already received connection. Let's see how to retrieve the data within the packets once they have been received.

## Retrieving Data From Packets
In order to retrieve the information from our received packet, the following must be written:

     client.OnReceive("Test", received => {
       PacketData<TestPacket> data = new PacketData<TestPacket>(received);
       Console.WriteLine("We have received some data from the server: " + data.packet.testString);
       
       return false;
     });

The following can be written on the server:

    server.OnReceive("Test", received => {
       PacketData<TestPacket> data = new PacketData<TestPacket>(received);
       Console.WriteLine("We have received some data from the client: " + data.packet.testString);
       
       return false;
     });

The values returned bears little weight at the moment. However, a value of true returned on the server, will cause the packet to be sent to all connections. (simply an echo, if packets are sent this way, then the modifications done within the OnReceive method will not be sent). This can be useful for only wanting to look at a received packet's information, while not modifying it.

Notice the use of the string "Test" here. This string is known as the **packet identifier** and denotes what the client/server will look when used in OnReceive. 

E.g...
You could create another test packet with the identifier of "Test2". The receive methods would also need to be given the string "Test2" or they would not be called.