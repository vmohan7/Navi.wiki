The process is divided into a few steps:

1. The NaviSDK creates a socket and starts listening for connections to that socket on the SERVER_PORT (8888).  
2. At the same time, it starts broadcasting its ipAddress using the UDP_SERVER_PORT (1204) to any other device listening on the REMOTE_PORT (19784). 
3. The Navi mobile app starts a UDP connection that listens for a broadcast from any ipAddress on the REMOTE_PORT (19784).
4. The Navi Mobile app receives the ipAddress and makes two connections to the first socket created by the NaviSDK on the SERVER_PORT (8888). The first connection is to send the transform data (rotation, position). The second is to send touch data.  
5. The NaviSDK sends confirmation that it recieves both connections and sends an event to the system that a device has connected. 