# **NetworkConnectivityChecker:**

## **Purpose:**

The NetworkConnectivityChecker class is a Dart utility package designed to determine the internet connectivity status of a device. It achieves this by attempting to establish a socket-connection to a list of predefined servers.

## **Functionality:**

1. Server List: The class maintains a list of server IP addresses to test against.
2. Connection Attempts: It iterates through the list, attempting to connect to each server using a socket.
3. Timeout: A timeout is set to prevent indefinite waiting for a connection.
4. Success and Failure: If a connection is successful, the class returns true indicating internet connectivity. If all attempts fail, it returns an ErrorOr.error().

## **Usage:**

To use the NetworkConnectivityChecker, simply call its isConnected() method:
```
final isConnected = await NetworkConnectivityChecker.isConnected();
  if (isConnected.hasError) {
    print(
        'Network: ${isConnected.error!.code}: ${isConnected.error!.message}: ${isConnected.error!.details}');
  } else {
    print('Network: ${isConnected.value}');
  }
```

You can customize the NetworkConnectivityChecker by passing in a user defined IP address and port if needed:
```
final customeConnection = await NetworkConnectivityChecker.isConnected(userServerIp:'216.58.214.14', userServerPort: 80);
```



### **What is a socket:**

A socket is a software object that acts as an end-point establishing a bi-directional network communication link between a server-side and a client-side program. Sockets will allow a stable connection all the time so that messages can be send back and forth.

* On the server-side  we create an IP address and bind that to a server socket server then the server will listen for connections from clients. If a client has connected we can then listen if the client sends messages to the server.
* On the client-side we will create a socket-connection to the server, then we listen to the socket-connection that will respond to changes for the server or we can write to that socket.

The socket connection is the communication link established between 2 sockets. This connection allows data to be sent back and forth between devices over a network.

https://www.youtube.com/shorts/hQCh2JtjhAk
