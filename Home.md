Description:<br>
The Server acts like a middle man. He waits for each client to send him a message, sends them the ip and port 
from the other client and gets out of the picture in order to create a p2p connection between the two clients.

The Clients send continuously packets to each other in order to achieved the UDP punchtrough and to get to a stable connection. 

How to start: <br>
First start the server. The server needs to be set up with port forwarding and to have a known ip address.
Then start a client with serverIP and port 7070.
After that another client with serverIP and port 7071. 
Those ports are only for the server client connection.
<br><br>
After the server binds the clients it will terminate.
And a p2p connection between the clients is established.