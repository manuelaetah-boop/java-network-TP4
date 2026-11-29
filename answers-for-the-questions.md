## Step6
Send lines containing accented characters (é, à, ç) and characters outside the Latin alphabet: are they received correctly?

Yes, as long as the client and the server both use UTF-8. The lines “Bonjour, ça va?” and “école d'ingénieurs” were received and echoed correctly. On Windows, we first had to run `chcp 65001` to set the console to UTF-8; otherwise the accented characters are already wrong when the client reads them from the keyboard, which is a problem of the console and not of the network. Characters outside the Latin alphabet (Greek, Japanese…) are also received correctly with UTF-8, since UTF-8 can encode every Unicode character.

What happens if the client and the server do not use the same encoding?

The text is corrupted. We used ISO-8859-1 for sending on the client side only, while the server still used UTF-8. “Hello” was still received correctly, because ASCII characters are encoded with the same bytes in both encodings. But the accented characters were lost: in ISO-8859-1, é is the single byte 0xE9, whereas in UTF-8 it takes two bytes (0xC3 0xA9). The byte 0xE9 alone is not a valid UTF-8 sequence, so the server replaced it with the Unicode replacement character (U+FFFD), which its console displayed as `?`. The server sent this character back, and the client displayed it as `�`. The original character cannot be recovered. Characters outside the Latin alphabet cannot be encoded in ISO-8859-1 at all, so they would be replaced by `?` before even being sent.

TCP only transports bytes, not characters: the encoding is part of the application protocol, and both sides must agree on it.

## Step7
What happens to the second cliente? Does it display the connection message, even though the server has not called accept() for it?

Yes. The second client displays “Connected to 127.0.0.1:8080”, because the three-way handshake is handled by the operating system, not by our program. As soon as the `ServerSocket` is created, the operating system accepts incoming connections and places them in a waiting queue (the backlog). On the client side, `new Socket(...)` returns as soon as the handshake is completed, so the client believes it is connected. On the server side, however, nothing is displayed for the second client, since “Client connected” is only printed after `accept()` returns.

What happens to the lines it has sent when the first client leaves?

They are not lost. The line sent by the second client was delivered by TCP and stored in the receive buffer of the connection on the server machine, but no one was reading it, so the second client stayed blocked on `readLine()`, waiting for the echo. When the first client typed `/quit`, the server accepted the second client from the queue, read the line waiting in the buffer and sent back the echo.

Where is the server blocked? Explain why.

The server is blocked in the loop handling the first client, on `reader.readLine()` on the first client's socket. Since the server has only one thread, it only goes back to `accept()` when the current client disconnects. Several clients can be connected at the TCP level, but only one is served at a time; the others wait in the queue.

## Step8
Stop a client abruptly (Ctrl+C) while it is connected: what does the server receive (null, or an exception)?

The server received `null`: it displayed “Client disconnected.” without any error message. When the client process is stopped, the operating system closes its socket and sends a FIN, which the server sees as a normal end of the stream. If the operating system had sent a reset (RST) instead, the server would have caught an `IOException` (“Connection reset”). In both cases, the socket is closed by the try-with-resources block and the server goes back to `accept()` and accepts new clients.

Check that no connection stays in the state CLOSE-WAIT.

No connection was in the state CLOSE-WAIT. This state appears on the side that has received a FIN but has not closed its own socket yet; it would remain forever if the server forgot to close the client's socket. Our server closes it automatically thanks to try-with-resources.

A connection in the state TIME-WAIT remains for about one minute on the side that closed first: why does TCP keep it?

For two reasons:
- If the last ACK of the connection is lost, the other side will retransmit its FIN, and the connection must still exist to answer it.
- It prevents delayed packets from the old connection from being received by a new connection using the same addresses and ports.

The state lasts twice the maximum segment lifetime (2 MSL).

## Step9
Identify the three-way handshake, the acknowledgments and the closing of the connection. How many packets are exchanged in total, compared with the same two messages sent with your UDP client?

The TCP session (connection, two messages, disconnection) contains 15 packets:

| Packets | Phase | Content |
|---|---|---|
| 5–7 | Three-way handshake | SYN, SYN-ACK, ACK |
| 8–11 | First message | data, ACK, echo, ACK |
| 12–15 | Second message | data, ACK, echo, ACK |
| 16–19 | Closing | FIN, ACK, FIN, ACK |

The SYN and SYN-ACK also carry options negotiated at the start of the connection (MSS, window scale, SACK). Each message takes four packets: the data, its acknowledgment, the echo and its acknowledgment. The acknowledgment numbers follow the number of bytes received: after the 7 bytes of “Hello\r\n”, the server answers with Ack=8. The connection is closed in four packets, because each direction is closed separately: the client, which closed first, sends a FIN, the server acknowledges it, then sends its own FIN, which the client acknowledges.

With UDP, the same two messages take only 2 packets: one datagram per message, with no connection setup, no acknowledgment and no closing. The UDP header is also smaller (8 bytes, against at least 20 bytes for TCP). This overhead is the price of the reliability of TCP.

## Step10
What do you observe in each case?

- Three short strings (13 bytes in total) sent with three consecutive `write()` calls were received in a single `read()`. During the one-second pause of the server, the three strings arrived in its receive buffer, and TCP delivered them as one continuous sequence of bytes: the server cannot know that they were sent in three writes.
- One block of 10,000 bytes sent with a single `write()` needed ten `read()` calls: nine of 1024 bytes (the size of the buffer) and one of 784 bytes. On the loopback interface the MSS is 65,495 bytes, so the block can travel in one segment; it is the `read()` calls that cut it into pieces.

With TCP, there is no correspondence between the writes and the reads: several writes can be merged into one read, and one write can be split into several reads. With UDP, each `send()` gives exactly one datagram, received by one `receive()`.

Why does the line protocol of Sections 1 and 2 avoid this problem?

Each message ends with a line break. `BufferedReader.readLine()` accumulates the bytes from the stream until it finds the end of the line, whatever the way they were grouped or split by TCP. Each call to `readLine()` therefore returns exactly one message.

## Step11
Compare the behaviour of TCP and UDP when the client sends to a server that is not started: which one reports an error, and when?

TCP reports the error immediately, when the client tries to connect: the operating system answers the SYN with a reset, and `new Socket(...)` throws a `ConnectException`. No data can be sent before the connection is established. UDP reports nothing: there is no connection, so `send()` succeeds even though the datagram is lost. The destination does answer each datagram with an ICMP Destination unreachable (Port unreachable) message, but the client is not informed of it at the time of the sending.

Which one tells the sender that the other side has left?

TCP. When the server was stopped and the client sent another message, the server's operating system answered with a reset and the client displayed “Connection error: Connection reset”. The other side leaving is signalled either by a reset (exception) or by a FIN (`readLine()` returns `null`). With UDP, the client sent its message without any error and was not informed that it was lost, even though an ICMP Port unreachable message was sent back on the network.

For UDP, try also with a DatagramSocket on which you have called connect(), and compare with the ICMP messages observed in TP 2.

Our UDP client calls `connect()`, so its socket only exchanges datagrams with the address and port of the server, and the operating system can associate the ICMP message with it. However, the ICMP message arrives after `send()` has returned, so it cannot be reported by this call. According to the documentation of `DatagramSocket`, the error is reported on a later operation on the socket, with a `PortUnreachableException`: at best one datagram too late, after a message has already been lost. Without `connect()`, the ICMP messages are still sent on the network, as observed in TP 2, but they are not reported to the application at all. A UDP application must therefore detect the problem itself, for example with acknowledgments and timeouts.

## Step12
a. Which mechanisms of TCP did you have to re-implement over UDP in TP 2 (sequence numbers, acknowledgments, retransmissions)? Which ones did you get for free here?

In TP 2, we re-implemented sequence numbers (Step 11), acknowledgments and retransmission after a timeout of one second (Step 12), and duplicate detection (Step 14). With TCP, all of them are provided by the protocol, as seen in the Wireshark capture of Step 9, and TCP also provides the mechanisms that were still missing at the end of TP 2:

| Mechanism | TP 2 (UDP) | TP 3 (TCP) |
|---|---|---|
| Sequence numbers | Implemented (Step 11) | Provided |
| Acknowledgments | Implemented (Step 12) | Provided |
| Retransmission on timeout | Implemented (Step 12) | Provided |
| Duplicate detection | Implemented (Step 14) | Provided |
| Adaptive timeout | Missing (fixed 1 s) | Provided |
| In-order delivery | Missing | Provided |
| Sliding window | Missing | Provided |
| Flow control | Missing | Provided |
| Congestion control | Missing | Provided |
| Connection management | Missing | Provided |

On the other hand, TCP removed one thing that UDP gave us for free: the boundaries of the messages. With TCP, the data is a stream of bytes, and we had to define the boundaries ourselves with a line protocol.

b. For which applications would you choose UDP rather than TCP, and why?

When the reliability mechanisms of TCP cost more than they bring:
- Real-time applications (voice over IP, video calls, online games): a packet that arrives late is useless, so it is better to lose it than to wait for its retransmission. With TCP, a lost segment also blocks all the following data until it is retransmitted, since the data must be delivered in order.
- Short request–response exchanges (DNS): a query and its answer each fit in one datagram, so the handshake and the closing of a TCP connection would take more packets than the exchange itself (15 packets with TCP against 2 with UDP in Step 9).
- Broadcast and multicast (DHCP, discovery of devices on a local network): a TCP connection only links two endpoints, whereas a UDP datagram can be sent to several receivers at once, as we did in TP 2.

TCP remains the right choice whenever all the data must arrive complete and in order, as for web pages, emails, file transfers or remote shells (SSH).