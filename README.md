
# Java Network Programming – TP4

## Project Overview

The main objective of this TP is to understand and implement network communication using Java sockets and the TCP and UDP transport protocols.

The TP progressively introduces client-server communication, data transmission, connection management, error handling, character encoding and network traffic analysis.

## Objectives

- Understand the differences between TCP and UDP.
- Implement TCP and UDP clients and servers in Java.
- Establish and manage TCP connections.
- Send and receive messages using network sockets.
- Handle connection and communication errors.
- Use UTF-8 character encoding.
- Understand the byte-stream nature of TCP.
- Analyze network traffic using Wireshark.
- Document Java classes and methods using Javadoc.

## Technologies and Tools

- Java
- Java Socket API
- TCP and UDP protocols
- Wireshark
- Ncat
- Git and GitHub
- Javadoc

## Project Structure

The repository is organized into separate directories corresponding to the different steps of the practical assignment.

| Step | Description |
|------|-------------|
| Step 1 | Initial TCP server implementation |
| Step 2 | TCP connection handling |
| Step 3 | TCP echo server implementation |
| Step 4 | TCP client implementation |
| Step 5 | Connection error handling |
| Step 6 | Character encoding using UTF-8 |
| Step 7 | Persistent TCP connections |
| Step 8 | Client-server communication improvements |
| Step 9 | TCP and UDP communication |
| Step 10 | Investigation of TCP byte-stream behavior |
| Step 11 | Final TCP communication and connected UDP socket |
| Step 12 | Theoretical questions and analysis |

## Prerequisites

- Java Development Kit (JDK 10 or later)
- Git
- Wireshark (for network traffic analysis)
- Ncat (for manual connection testing)


### TCP Communication

Compile the TCP server and client:

```bash
javac TCPServer.java TCPClient.java
```

Start the server in a terminal:

```bash
java TCPServer 8080
```

Start the client in another terminal:

```bash
java TCPClient localhost 8080
```

Enter a message in the client terminal. The server receives the message and sends a response containing the client's IP address.

Type `/quit` to stop the TCP client.

### UDP Communication

Compile the UDP server and client:

```bash
javac UDPServer.java UDPClient.java
```

Start the UDP server:

```bash
java UDPServer 8080
```

Start the UDP client in another terminal:

```bash
java UDPClient localhost 8080
```

Enter messages in the client terminal. Each message is sent as a separate UDP datagram and displayed by the server.

To stop the UDP client:

- Linux/macOS: Ctrl+D
- Windows: Ctrl+Z followed by Enter

## Network Traffic Analysis

Wireshark is used to observe and analyze TCP and UDP communication, including:

- TCP connection establishment.
- TCP data transmission.
- TCP connection termination.
- UDP datagram transmission.
- Differences between TCP and UDP behavior.

## Documentation

The Java source files are documented using Javadoc.

The documentation describes the purpose of classes, attributes, constructors, methods, parameters, return values and exceptions.

## Authors

- ACOSTA MONTAÑO Salomé
- ETAH EBOUGA Manuela Carmen Neyla


## Academic Year

2026–2027

## Conclusion

This practical assignment provides hands-on experience with Java network programming and highlights the fundamental differences between TCP and UDP communication.
