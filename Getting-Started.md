## ScapeNet can be used entirely independently, but is built with Unity in mind.

Setting up a connection with ScapeNet is easy, but there are a few different approaches, which depends on what you are creating. ScapeNet uses something called **'Networkers'**, these are basically, the Lidgren side of the library. They interact directly with Lidgren to sort all packets that are received and send the appropriate ones where they need to go. In the future you will be able to customise these easily with no, or very little Lidgren knowledge. 

Four Networkers are included by default, there are two for the client, and two for the server:
* Networker_Client
* Networker_Client_Unity
* Networker_Server
* Networker_Server_Unity

Each of these 'Networkers' support the custom packet system at the heart of ScapeNet, but the '_Unity' variants provide the player and object system, providing each player and object with unique id's, and support for a number of features including: updating a new client on connection (sending over existing objects and their current position), object instantiation, object position and rotation sync, as well as disconnect, and object deletion support. Before using ScapeNet, the desired Networker pair must be selected based on what you would like from ScapeNet.

The following code is specific to the Networker_Unity variants, however the code is exactly the same for the standard variants, but with the _Unity parts removed.

Let's open a server:

     Networker_Server_Unity server = new Networker_Server_Unity();
     server.Setup("NetworkName", 7777);
     server.HostServer(100, 10, "approvalcode");


