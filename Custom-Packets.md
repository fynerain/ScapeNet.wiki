Creating your own packet type is easy, but to make it even easier i would simply copy and paste one of the pre-existing packets, and modify it to your own.

First, here are some simple rules about creating a packet:
- A packet must inherit Packet<classname>
- A packet must have a constructor, taking in a string and passing it to base.


Here is the definition for the TestPacket:

```c#
public class TestPacket : Packet<TestPacket>
{
    public string testString;

    public TestPacket(string packet_name) : base(packet_name){}

    public override TestPacket OpenPacketFromMessage(NetIncomingMessage msg)
    {
        TestPacket packet = new TestPacket(packet_identifier);       
        packet.testString = msg.ReadString()      

        return packet;
    }

    public override NetOutgoingMessage PackPacketIntoMessage(NetOutgoingMessage msg,  TestPacket packet)
    {
        msg.Write(packet.testString);
        return msg;
    }
       
}
```

'OpenPacketFromMessage' is called when the packet is received. This expects a returned packet, with the information from the message. For each thing that is written to the packet in the ;PackPacketIntoMessage' method, 'OpenPacketFromMessage' expects you to read each field to a packet object.

'PackPacketIntoMessage' is called before a packet is packaged and sent. It requires you to write each field to the message, and return said message.