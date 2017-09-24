
# Why WebSocket
* Create full-duplex connection to Server on Browser.
* To connect server with  lower overheads.
* Need data be more real-time.

# What is WebSocket
* A communication protocol base on TCP connection.
* Carry out full-duplex communication between Browser and Server.

# How WebSocket establish connection
**To establish a WebSocket connection Browser and Server should do following handshake(steps)**
1. **Browser sends a Http GET request to upgrade connection, as show in header.**
![Get_Request_To_Server](https://4.bp.blogspot.com/-RfpBDEUuY-E/WcYY6UBXxOI/AAAAAAAAA7Q/pThgQB929b8vSAw7hMp-W4f4tN5xpjqiQCLcBGAs/s1600/1.png)
2. **Sever respond Switching Protocols then upgrade connection, from Http to WebSocket.**
![Respones_From_Server](https://1.bp.blogspot.com/-eWpYKT1SgwU/WcYY6Vfk3uI/AAAAAAAAA7U/hXribrsU7ccrUULxwaa7N4fqGRynJeGEgCLcBGAs/s1600/2.png)
3. **Connection established.**
![Connection_Established](https://2.bp.blogspot.com/-oDQxZbNtNlU/WcYY6Z9YbuI/AAAAAAAAA7M/EetkiQXxViQnVVpa0bfjsUSpk446EeFTQCLcBGAs/s1600/3.png)



