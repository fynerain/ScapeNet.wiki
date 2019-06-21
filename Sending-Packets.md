Now we will proceed to sending packets, both from the server to the client, and the client to the server.
This will follow using a default packet type, known as the **TestPacket**, its structure allows it to hold a single string.

First, there are a number of default packet types (we will cover how to create new ones in the following page), they are as follows:

- Test Packet (D_Test)
- Connection Packet (D_Connection)
- Instantiate Packet (D_Instantiate)
- Delete Packet (D_Delete)
- PositionRotation Packet (D_PositionRotation)
- OnConnect Packet (D_OnConnect)

Each of the above packets are internally used by the library, but they can be manually sent if needed or desired. The test packet has no 'receivers' by default on either the client or server, but it's type has already been defined and been registered internally.


## Sending
Let's send a test packet to the server from the client:

    TestPacket packet = new TestPacket("D_Test");
    packet.testString = "I am the client!";
    client.SendPacket(packet);