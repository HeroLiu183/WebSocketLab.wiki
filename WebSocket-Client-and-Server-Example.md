# WebSocket
#### Why
* 

#### What is WebSocket
* A protocol base on TCP connection
* Carry out full-duplex communication between Browser and Server

#### Who

#### How
To establish a WebSocket connection Browser and Server should do following steps(handshake)
1. Browser sends a Http GET request to upgrade connection, as show in header.
![Get_Request_To_Server](https://drive.google.com/file/d/0Bzaf81QMbIGjazc4eV9nT014MXc/view?usp=sharing)
2. Sever respond Switching Protocols then upgrade connection, from Http to WebSocket.
![Respones_From_Server](https://drive.google.com/open?id=0Bzaf81QMbIGjS0Z1cGlZcDZtWkE)
3. Connection established.
![Connection_Established](https://drive.google.com/file/d/0Bzaf81QMbIGjRC1BdWN1RDJPZFE/view?usp=sharing)

# Reference
* [Server Code - MDN web doc](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_server)
* [Client Code - tutorialspoint](https://www.tutorialspoint.com/html5/html5_websocket.htm)
* [Overview - Wikipedia](https://en.wikipedia.org/wiki/WebSocket)

