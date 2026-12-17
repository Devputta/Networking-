
# TCP and UDP --- Complete Networking Notes

> **Repository:**
> [Devputta/Networking-](https://github.com/Devputta/Networking-.git)\
> **Module:** Transport Layer --- TCP and UDP\
> **Level:** Beginner to interview / practical networking\
> **Maintainer:** DevPutta · Vibe Coder

------------------------------------------------------------------------

## Table of Contents

1.  [Learning roadmap](#1-learning-roadmap)
2.  [Where TCP and UDP fit](#2-where-tcp-and-udp-fit)
3.  [Core networking vocabulary](#3-core-networking-vocabulary)
4.  [TCP fundamentals](#4-tcp-fundamentals)
5.  [TCP connection
    establishment](#5-tcp-connection-establishment-three-way-handshake)
6.  [TCP data transfer and
    reliability](#6-tcp-data-transfer-and-reliability)
7.  [TCP flow and congestion
    control](#7-tcp-flow-and-congestion-control)
8.  [TCP termination and states](#8-tcp-connection-termination)
9.  [TCP header and flags](#9-tcp-header-and-flags)
10. [UDP fundamentals](#10-udp-fundamentals)
11. [UDP header and checksum](#11-udp-header-and-checksum)
12. [TCP vs UDP comparison](#12-tcp-vs-udp-comparison)
13. [Ports and common services](#13-ports-and-common-services)
14. [Real-world use cases](#14-real-world-use-cases)
15. [Socket programming examples](#15-socket-programming-examples)
16. [Testing and troubleshooting](#16-testing-and-troubleshooting)
17. [Security considerations](#17-security-considerations)
18. [Common misconceptions and
    facts](#18-common-misconceptions-and-facts)
19. [Interview questions and
    answers](#19-interview-questions-and-answers)
20. [Revision sheet](#20-revision-sheet)
21. [References](#21-references)

------------------------------------------------------------------------

## 1. Learning roadmap

Learn in this order:

1.  Understand IP addresses, packets, ports, and the OSI/TCP-IP models.
2.  Learn why the transport layer exists.
3.  Understand TCP connection setup, sequence numbers, acknowledgements,
    and retransmission.
4.  Study TCP flow control, congestion control, and connection closure.
5.  Learn UDP datagrams, its header, and what reliability it does not
    provide.
6.  Compare the protocols and identify suitable applications.
7.  Run the Python socket examples and inspect traffic with Wireshark.

**Learning outcome:** You should be able to explain how an application
sends data from one process to another, why TCP and UDP behave
differently, and how to test each protocol.

## 2. Where TCP and UDP fit

TCP and UDP are transport-layer protocols. They operate above IP and
provide communication services to applications.

``` text
+------------------------------------------+
| Application layer                        |
| HTTP / HTTPS / DNS / SSH / games / etc.  |
+------------------------------------------+
| Transport layer                          |
| TCP                 | UDP                |
| reliable byte stream| datagrams          |
+------------------------------------------+
| Internet layer                           |
| IPv4 / IPv6                              |
+------------------------------------------+
| Link / Network access                    |
| Ethernet / Wi-Fi                         |
+------------------------------------------+
| Physical medium                          |
| copper / fibre / radio                   |
+------------------------------------------+
```

### What does the transport layer do?

-   Provides process-to-process communication.
-   Uses port numbers to identify application endpoints.
-   Multiplexes data from multiple applications.
-   May provide reliability, ordering, flow control, and congestion
    control.
-   Uses IP underneath to move packets between hosts.

### Encapsulation

When an application sends data, each layer adds its own header.

``` text
Application data
       |
       v
+----------------------+----------------+
| TCP header           | Application data|
+----------------------+----------------+
       TCP segment
       |
       v
+----------------------+----------------+
| IP header            | TCP segment     |
+----------------------+----------------+
       IP packet
       |
       v
+----------------------+----------------+
| Link header          | IP packet       |
+----------------------+----------------+
       Frame
```

With UDP, the transport unit is called a **UDP datagram**. IP packets
may be fragmented in some circumstances, but applications should not
depend on fragmentation for normal operation.

## 3. Core networking vocabulary

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Host                                A device connected to a network

  Client                              Application that initiates a
                                      request or connection

  Server                              Application that listens for and
                                      handles requests

  IP address                          Identifies a network
                                      interface/address at the IP layer

  Port                                16-bit number identifying an
                                      application endpoint

  Socket                              Operating-system communication
                                      endpoint, commonly identified by
                                      protocol, IP and port

  Segment                             TCP transport protocol data unit

  Datagram                            UDP transport protocol data unit;
                                      also a term used at IP layer

  Payload                             Actual application data carried by
                                      a protocol

  MTU                                 Maximum transmission unit of a link

  MSS                                 Maximum TCP payload size advertised
                                      by a TCP endpoint

  RTT                                 Round-trip time for a packet and
                                      its response

  Bandwidth                           Capacity of a link, usually bits
                                      per second

  Latency                             Time taken for data to travel

  Jitter                              Variation in packet delay

  Packet loss                         Data packet does not reach its
                                      intended destination

  Checksum                            Value used to detect certain
                                      transmission errors
  -----------------------------------------------------------------------

### IP address + port = endpoint

Example:

``` text
Client: 192.0.2.10:51500
Server: 203.0.113.20:443
Protocol: TCP
```

The combination of source and destination IP addresses, source and
destination ports, and transport protocol identifies a flow. The exact
socket API representation varies by operating system.

### Port number ranges

-   **0--1023:** System / well-known ports.
-   **1024--49151:** Registered ports.
-   **49152--65535:** Dynamic / private ports.

These are IANA ranges. Operating systems commonly allocate ephemeral
client ports from a configurable portion of the dynamic range.

## 4. TCP fundamentals

**TCP = Transmission Control Protocol**

TCP is a connection-oriented transport protocol. It provides
applications with a reliable, ordered **byte stream** between two
endpoints.

### Main characteristics

1.  Connection-oriented: endpoints establish connection state before
    normal data transfer.
2.  Reliable: lost data is recovered through retransmission.
3.  Ordered: bytes are delivered to the receiving application in
    sequence.
4.  Full-duplex: both endpoints can send data independently.
5.  Byte-stream: TCP does not preserve application message boundaries.
6.  Flow control: receiver advertises how much data it can accept.
7.  Congestion control: sender adjusts transmission according to network
    conditions.
8.  Error detection: TCP uses a checksum to detect corruption in the TCP
    segment.

### Simple analogy

TCP is like sending numbered pages of a document and asking the receiver
to confirm which bytes have arrived. If data is missing, TCP can
retransmit it.

### TCP communication overview

``` text
Application A                              Application B
     |                                          |
     |---- establish connection --------------->|
     |<--- connection accepted -----------------|
     |                                          |
     |---- bytes 1..100 ------------------------>|
     |<--- ACK: next expected byte 101 ----------|
     |                                          |
     |---- bytes 101..200 ----X (lost)           |
     |                                          |
     |---- retransmit missing bytes ------------>|
     |<--- ACK ----------------------------------|
     |                                          |
```

### TCP does not provide

-   Encryption by itself.
-   Authentication of the remote application by itself.
-   A guarantee that the remote application has processed or saved the
    data merely because TCP acknowledged it.
-   A built-in application message format.
-   A built-in guarantee that a connection is alive forever.

Use TLS for transport encryption and authentication where appropriate.
Applications need their own acknowledgements when they must confirm
business-level processing.

## 5. TCP connection establishment: three-way handshake

TCP normally establishes a connection using a three-way handshake.

### Diagram

``` text
Client                                      Server
  |                                           |
  | -------- SYN, Seq = x ------------------->|
  |                                           |
  | <---- SYN + ACK, Seq = y, Ack = x+1 ------|
  |                                           |
  | -------- ACK, Ack = y+1 ----------------->|
  |                                           |
  |          CONNECTION ESTABLISHED           |
```

### Step-by-step

1.  **SYN:** Client requests a connection and sends its initial sequence
    number `x`.
2.  **SYN-ACK:** Server acknowledges `x` with `x + 1` and sends its own
    initial sequence number `y`.
3.  **ACK:** Client acknowledges the server's sequence number with
    `y + 1`.

The connection is now established and application data can be exchanged.

### Why three steps?

-   Both sides communicate their initial sequence numbers.
-   Both sides acknowledge the other side's sequence number.
-   Both sides establish synchronized connection state.

### Sequence number example

Assume:

-   Client initial sequence number = 1000
-   Server initial sequence number = 5000

``` text
Client -> Server: SYN, Seq=1000
Server -> Client: SYN-ACK, Seq=5000, Ack=1001
Client -> Server: ACK, Ack=5001
```

SYN consumes one sequence number. Therefore, the acknowledgement is one
greater than the SYN sequence number.

### SYN flood

A SYN flood is a denial-of-service technique that creates many
incomplete connection attempts, consuming server resources. Defences can
include SYN cookies, rate limiting, filtering, and appropriate
backlog/resource tuning.

## 6. TCP data transfer and reliability

### 6.1 Sequence numbers

TCP numbers bytes in the stream. A segment's sequence number identifies
the first data byte carried in that segment (with special handling when
SYN is set).

Example:

``` text
First segment:  Seq=1001, 100 bytes
Byte range:     1001 to 1100

Next segment:   Seq=1101, 100 bytes
Byte range:     1101 to 1200
```

### 6.2 Acknowledgements (ACK)

An acknowledgement number usually identifies the **next byte expected**.

If the receiver has received bytes 1001 through 1100, it can send:

``` text
ACK = 1101
```

This is cumulative acknowledgement: it confirms receipt of all preceding
bytes in sequence.

### 6.3 Retransmission

If data appears to be lost, TCP can retransmit it. Loss can be inferred
through mechanisms such as a retransmission timeout or duplicate
acknowledgements / loss-recovery algorithms.

``` text
Sender                         Receiver
  |                               |
  |------ Seq 1 ----------------->|
  |<----- ACK 2 ------------------|
  |                               |
  |------ Seq 2 --------X          |  Lost
  |                               |
  |------ Seq 3 ----------------->|  Arrives out of order
  |<----- duplicate ACK 2 --------|
  |------ Seq 2 (retransmit) ---->|
  |<----- cumulative ACK 4 -------|
```

This is a simplified illustration. Modern TCP loss recovery is more
sophisticated than waiting for a fixed number of duplicate ACKs.

### 6.4 Timeout and RTT

-   **RTT:** Round-trip time between sending a segment and receiving the
    corresponding acknowledgement.
-   **RTO:** Retransmission timeout; TCP estimates it using measured
    timing and variation.
-   If the timer expires without acknowledgement, TCP retransmits as
    specified by its recovery algorithms.

Do not assume every lost packet is retransmitted after one fixed
universal timeout. RTO is dynamically calculated.

### 6.5 Duplicate ACK and fast retransmit

Duplicate ACKs can indicate that a segment is missing while later data
has arrived. Traditional fast retransmit reacts after a threshold of
duplicate ACKs, commonly three, but modern implementations may use more
advanced loss detection and recovery.

### 6.6 Checksum

TCP checksum helps detect corruption in the TCP header and data,
together with an IP pseudo-header. A failed checksum causes the segment
to be discarded; TCP reliability mechanisms may then recover the missing
data.

### 6.7 Byte stream: an important fact

TCP is a stream, not a message protocol.

If an application writes `HELLO` and then `WORLD`, the receiver might
read `HELLOWORLD`, `HEL` followed by `LOWORLD`, or other groupings.
Application code must implement message framing, for example:

-   Fixed-size messages.
-   Delimiter such as newline.
-   Length-prefixed messages.
-   A structured protocol format.

**Important:** One `send()` call does not guarantee one matching
`recv()` call.

## 7. TCP flow and congestion control

These solve different problems.

### 7.1 Flow control

Flow control protects the **receiver** from being overwhelmed.

TCP uses a receive window (`rwnd`) advertised by the receiver.

Example:

``` text
Receiver buffer capacity available:  8,000 bytes
Advertised receive window:            8,000 bytes
Sender should keep unacknowledged data within the allowed window.
```

If the receiver buffer becomes full, it can advertise a zero window. The
sender pauses normal new-data transmission and uses persist/zero-window
probing behavior to discover when the window opens again.

### 7.2 Congestion control

Congestion control protects the **network** from overload.

TCP maintains a congestion window (`cwnd`) and uses algorithms to
regulate sending based on congestion signals.

Common concepts:

-   **Slow start:** grows the congestion window rapidly at first.
-   **Congestion avoidance:** grows it more cautiously.
-   **Fast retransmit:** can retransmit suspected lost data before an
    RTO.
-   **Fast recovery:** recovery behavior used by some congestion-control
    algorithms.
-   **ECN:** Explicit Congestion Notification can signal congestion
    without requiring packet drops when supported along the path.

The exact algorithms and details depend on the TCP implementation and
congestion-control algorithm.

### 7.3 Effective sending window

A useful simplified model is:

``` text
Usable sending window = min(rwnd, cwnd)
```

-   `rwnd` is receiver-advertised capacity.
-   `cwnd` is sender's congestion-control limit.

### Flow control vs congestion control

  Flow control                         Congestion control
  ------------------------------------ ---------------------------------
  Protects receiver                    Protects network
  Based on receiver capacity           Based on network congestion
  Uses receive window (`rwnd`)         Uses congestion window (`cwnd`)
  Avoids overflowing receiver buffer   Avoids overloading the path

## 8. TCP connection termination

A normal TCP close commonly uses a four-segment exchange because each
direction is closed independently.

``` text
Client                                      Server
  |                                           |
  | -------- FIN ---------------------------->|
  | <------- ACK ------------------------------|
  |                                           |
  | <------- FIN ------------------------------|
  | -------- ACK ----------------------------->|
  |                                           |
  |             CONNECTION CLOSED             |
```

### FIN and ACK

-   **FIN:** Sender has no more data to send in that direction.
-   **ACK:** Acknowledges received sequence space.
-   The other endpoint may continue sending data after receiving a FIN,
    until it also closes its direction. This is called a half-close.

### TIME_WAIT

The endpoint that actively closes typically enters `TIME_WAIT`.

Why?

1.  Allows delayed duplicate segments to expire from the network.
2.  Ensures the final ACK can be retransmitted if needed when the peer
    repeats its FIN.

TIME_WAIT is normal TCP behavior, not automatically a fault.

### RST

RST (reset) aborts or rejects a connection rather than performing a
normal graceful close. Applications may see a connection reset error.

### Important TCP states

  -----------------------------------------------------------------------
  State                               Meaning
  ----------------------------------- -----------------------------------
  LISTEN                              Waiting for incoming connections

  SYN-SENT                            SYN sent; waiting for response

  SYN-RECEIVED                        SYN received and SYN-ACK sent

  ESTABLISHED                         Connection is open for data
                                      transfer

  FIN-WAIT-1                          Local endpoint sent FIN

  FIN-WAIT-2                          FIN acknowledged; waiting for peer
                                      FIN

  CLOSE-WAIT                          Peer sent FIN; local application
                                      has not fully closed

  CLOSING                             Both endpoints sent FIN before
                                      acknowledging the other's FIN

  LAST-ACK                            Waiting for acknowledgement of
                                      local FIN

  TIME-WAIT                           Waiting to ensure old segments
                                      expire and final ACK is reliable

  CLOSED                              No connection state
  -----------------------------------------------------------------------

## 9. TCP header and flags

A TCP header is at least 20 bytes and can be larger when options are
present.

### Simplified TCP header figure

``` text
  0                   15 16                  31
 +----------------------+----------------------+
 | Source Port (16)     | Destination Port (16) |
 +----------------------+----------------------+
 | Sequence Number (32)                        |
 +---------------------------------------------+
 | Acknowledgment Number (32)                   |
 +----+------+--------+-------------------------+
 |Offset|Resvd| Flags  | Window Size (16)        |
 +----------------------+----------------------+
 | Checksum (16)        | Urgent Pointer (16)   |
 +----------------------+----------------------+
 | Options (if present)                         |
 +---------------------------------------------+
 | Application data ...                         |
 +---------------------------------------------+
```

### Important fields

-   Source port: sending application's port.
-   Destination port: receiving application's port.
-   Sequence number: byte sequence position.
-   Acknowledgement number: next byte expected when ACK is set.
-   Data offset: TCP header length.
-   Flags: control connection and data behavior.
-   Window: receiver's advertised window.
-   Checksum: detects corruption.
-   Urgent pointer: used with the URG flag; rarely used by modern
    applications.
-   Options: extensions such as MSS, window scale, SACK permitted,
    timestamps.

### TCP flags

  Flag   Meaning
  ------ ----------------------------------------------------
  SYN    Synchronize sequence numbers / initiate connection
  ACK    Acknowledgement field is valid
  FIN    Sender has finished sending
  RST    Reset connection
  PSH    Push function indication
  URG    Urgent pointer is significant
  ECE    ECN echo
  CWR    Congestion window reduced

### Common flag combinations

-   `SYN`: connection initiation.
-   `SYN, ACK`: accept and acknowledge initiation.
-   `ACK`: acknowledge data or control information.
-   `FIN, ACK`: graceful close request.
-   `RST`: reset.

### TCP options worth knowing

-   **MSS:** Maximum TCP payload size an endpoint is willing to receive
    in a segment.
-   **Window Scale:** Allows larger receive windows than the base 16-bit
    window field.
-   **SACK Permitted / SACK:** Selective Acknowledgement helps report
    non-contiguous received data.
-   **Timestamps:** Can assist RTT measurement and protection against
    wrapped sequence numbers.

## 10. UDP fundamentals

**UDP = User Datagram Protocol**

UDP is a connectionless transport protocol. It sends independent
datagrams without establishing a TCP-style connection.

### Main characteristics

1.  Connectionless: no handshake is required by UDP itself.
2.  Message-oriented: each send operation corresponds to a datagram,
    subject to API and size constraints.
3.  Best-effort: UDP does not guarantee delivery.
4.  No built-in retransmission.
5.  No built-in ordering.
6.  No built-in flow control.
7.  No built-in congestion control.
8.  Small header: 8 bytes.
9.  Supports unicast, multicast, and broadcast use cases subject to IP
    and network support.

### UDP communication

``` text
Application A                              Application B
     |                                          |
     |------ UDP datagram 1 ------------------->|
     |------ UDP datagram 2 --------X            | Lost
     |------ UDP datagram 3 ------------------->|
     |                                          |
     |   No UDP-level ACK or retransmission     |
```

The application may build its own acknowledgement, retransmission,
ordering, and congestion-control mechanisms if needed.

### Analogy

UDP is like sending individual postcards. Each postcard is independent.
The postal service may deliver them, delay them, reorder them, or lose
one; the postcard protocol itself does not request a receipt or resend a
missing card.

### What UDP provides

-   Source and destination ports.
-   Datagram boundaries.
-   Length field.
-   Checksum-based error detection (mandatory in IPv6; IPv4 UDP checksum
    can be zero to indicate no checksum).
-   Low protocol overhead.

### What UDP does not provide

-   Guaranteed delivery.
-   Guaranteed ordering.
-   Duplicate suppression.
-   Retransmission.
-   Connection establishment.
-   Receiver flow control.
-   Network congestion control.

UDP is not automatically faster in every situation. Application
behavior, packet size, network conditions, and reliability requirements
matter.

## 11. UDP header and checksum

UDP header is exactly 8 bytes.

### UDP header figure

``` text
  0                   15 16                  31
 +----------------------+----------------------+
 | Source Port (16)     | Destination Port (16) |
 +----------------------+----------------------+
 | Length (16)          | Checksum (16)         |
 +----------------------+----------------------+
 | Application data ...                         |
 +---------------------------------------------+
```

### Header fields

  ------------------------------------------------------------------------
  Field                                         Size Meaning
  --------------------- ---------------------------- ---------------------
  Source Port                                16 bits Sender port; may be
                                                     zero when no reply
                                                     port is needed

  Destination Port                           16 bits Destination
                                                     application port

  Length                                     16 bits Header + data length
                                                     in bytes; minimum 8

  Checksum                                   16 bits Error-detection
                                                     checksum
  ------------------------------------------------------------------------

### UDP checksum facts

-   Covers the UDP header and data plus an IP pseudo-header.
-   Mandatory for IPv6 UDP, with a narrowly defined exception for
    certain tunnel uses.
-   In IPv4, a zero checksum field indicates that no UDP checksum was
    generated.
-   A checksum detects some accidental corruption; it is not encryption
    or authentication.

### Datagram size and fragmentation

Large UDP datagrams may be fragmented at the IP layer (depending on IP
version and network behavior). Fragmentation reduces reliability because
loss of a fragment can make the whole datagram unusable. Applications
should generally avoid relying on IP fragmentation and should choose
packet sizes that fit the path MTU or use appropriate
discovery/packetization techniques.

## 12. TCP vs UDP comparison

  -----------------------------------------------------------------------
  Feature                 TCP                     UDP
  ----------------------- ----------------------- -----------------------
  Full name               Transmission Control    User Datagram Protocol
                          Protocol                

  Connection model        Connection-oriented     Connectionless

  Setup handshake         Yes, normally 3-way     No

  Data model              Ordered byte stream     Independent datagrams

  Reliability             Built-in retransmission No built-in delivery
                          and ACKs                guarantee

  Ordering                In-order byte stream    No ordering guarantee

  Flow control            Yes                     No

  Congestion control      Yes                     No built-in transport
                                                  mechanism

  Header size             20 bytes minimum        8 bytes

  Message boundaries      Not preserved           Preserved as datagrams

  Multicast               No native TCP multicast Can support IP
                                                  multicast

  Broadcast               No                      Can support IPv4
                                                  broadcast

  Typical fit             Web, file transfer, SSH DNS, real-time media,
                                                  games, QUIC transport

  Overhead                More protocol state and Smaller transport
                          control                 header
  -----------------------------------------------------------------------

### Which should you choose?

Choose TCP when: - Every byte must arrive reliably and in order. - You
want mature transport reliability and congestion control. - Your
application uses a protocol built around a byte stream.

Choose UDP when: - Your application needs datagrams. - It can tolerate
some loss or implement its own recovery. - Multicast/broadcast is
useful. - You need control over reliability and timing behavior.

**Do not choose UDP simply because you think it is always faster.** A
poorly designed UDP application can perform worse and can be unfair or
harmful to a congested network.

## 13. Ports and common services

Port numbers are conventions, not proof of what application is running.
A service can be configured to use a different port.

  Service                    Common port Transport
  ------------------------ ------------- ---------------------------------
  FTP control                         21 TCP
  SSH                                 22 TCP
  Telnet                              23 TCP
  SMTP submission / mail              25 TCP
  DNS                                 53 UDP and TCP
  DHCP server                         67 UDP
  DHCP client                         68 UDP
  HTTP                                80 TCP
  POP3                               110 TCP
  NTP                                123 UDP
  IMAP                               143 TCP
  SNMP                               161 UDP
  HTTPS                              443 TCP commonly; QUIC uses UDP 443
  SMB                                445 TCP
  Syslog                             514 UDP commonly; TCP also used
  SMTP submission                    587 TCP
  LDAPS                              636 TCP
  IMAPS                              993 TCP
  POP3S                              995 TCP
  RDP                               3389 TCP and UDP may be used

### Why does DNS use both TCP and UDP?

DNS commonly uses UDP for ordinary queries due to low overhead. TCP is
also used, for example, for zone transfers and when a response requires
TCP fallback or is otherwise sent over TCP. Modern DNS behavior is more
nuanced than "DNS is always UDP."

### HTTPS and HTTP/3

-   HTTP/1.1 and HTTP/2 commonly use TCP with TLS.
-   HTTP/3 uses QUIC, which runs over UDP and integrates TLS 1.3.
-   QUIC adds connection management, reliability, congestion control,
    and stream features above UDP. It is incorrect to say HTTP/3 is
    unreliable just because QUIC uses UDP.

## 14. Real-world use cases

### TCP use cases

-   Web applications using HTTP/1.1 or HTTP/2.
-   Secure remote login using SSH.
-   File transfers requiring complete ordered data.
-   Database client/server connections.
-   Email transfer and access protocols.

### UDP use cases

-   DNS queries in common cases.
-   Voice and video communication where late data may be less useful
    than timely data.
-   Online games where an application may prioritize current state
    updates.
-   DHCP.
-   NTP.
-   Multicast streaming and discovery protocols.
-   QUIC and HTTP/3 transport.

### Why video calls often use UDP

A video frame that arrives too late may be less useful than a newer
frame. Real-time applications may prefer timely delivery and use their
own strategies for jitter buffering, loss concealment, retransmission of
selected data, or forward error correction.

## 15. Socket programming examples

These examples use Python's standard `socket` library. Run the server in
one terminal and the client in another terminal on the same machine.

### 15.1 TCP server

Save as `tcp_server.py`:

``` python
import socket

HOST = "127.0.0.1"
PORT = 5000

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server:
    server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server.bind((HOST, PORT))
    server.listen()

    print(f"TCP server listening on {HOST}:{PORT}")

    conn, address = server.accept()
    with conn:
        print("Connected by:", address)

        while True:
            data = conn.recv(1024)
            if not data:
                break

            message = data.decode("utf-8")
            print("Client:", message)

            reply = f"Server received: {message}"
            conn.sendall(reply.encode("utf-8"))
```

### 15.2 TCP client

Save as `tcp_client.py`:

``` python
import socket

HOST = "127.0.0.1"
PORT = 5000

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as client:
    client.connect((HOST, PORT))

    message = "Hello from TCP client"
    client.sendall(message.encode("utf-8"))

    response = client.recv(1024)
    print("Server:", response.decode("utf-8"))
```

Run:

``` bash
# Terminal 1
python tcp_server.py

# Terminal 2
python tcp_client.py
```

**Important:** This small example sends one short message. Real TCP
applications need framing and loops for partial reads/writes, timeouts,
errors, multiple clients, and graceful shutdown.

### 15.3 UDP server

Save as `udp_server.py`:

``` python
import socket

HOST = "127.0.0.1"
PORT = 6000

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as server:
    server.bind((HOST, PORT))
    print(f"UDP server listening on {HOST}:{PORT}")

    while True:
        data, address = server.recvfrom(1024)
        message = data.decode("utf-8")

        print(f"Received from {address}: {message}")

        reply = f"UDP server received: {message}"
        server.sendto(reply.encode("utf-8"), address)
```

### 15.4 UDP client

Save as `udp_client.py`:

``` python
import socket

HOST = "127.0.0.1"
PORT = 6000

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as client:
    message = "Hello from UDP client"
    client.sendto(message.encode("utf-8"), (HOST, PORT))

    client.settimeout(3)
    try:
        data, server = client.recvfrom(1024)
        print("Server:", data.decode("utf-8"))
    except socket.timeout:
        print("No response received within 3 seconds")
```

Run:

``` bash
# Terminal 1
python udp_server.py

# Terminal 2
python udp_client.py
```

### Socket API quick reference

  Function                 Purpose
  ------------------------ -----------------------------------------
  `socket()`               Create a socket
  `bind()`                 Attach socket to local IP/port
  `listen()`               Mark TCP socket as passive/listening
  `accept()`               Accept an incoming TCP connection
  `connect()`              Initiate a connection or set a UDP peer
  `send()` / `sendall()`   Send stream data
  `recv()`                 Receive stream data
  `sendto()`               Send a datagram to an address
  `recvfrom()`             Receive a datagram and sender address
  `close()`                Close a socket

Python socket documentation:
https://docs.python.org/3/library/socket.html

## 16. Testing and troubleshooting

### Useful Windows commands

``` powershell
# Show listening and established TCP connections
netstat -ano

# Show TCP connections only
netstat -ano -p tcp

# Show UDP endpoints
netstat -ano -p udp

# Test whether a TCP port is reachable
Test-NetConnection example.com -Port 443

# DNS lookup
nslookup example.com

# Display IP configuration
ipconfig /all

# Show route to destination
tracert example.com
```

### Useful Linux commands

``` bash
# Listening TCP and UDP sockets
ss -tuln

# TCP connections with process information (permissions may be needed)
ss -tpn

# Test TCP connection
nc -vz example.com 443

# DNS lookup
dig example.com

# Capture traffic (permissions may be needed)
sudo tcpdump -i any 'tcp or udp'
```

### Wireshark practice

1.  Install Wireshark from https://www.wireshark.org/.
2.  Select the active network interface.
3.  Start capture.
4.  Visit a website or run the Python socket examples.
5.  Use display filters:

``` text
tcp
udp
tcp.port == 5000
udp.port == 6000
tcp.flags.syn == 1
tcp.flags.fin == 1
tcp.flags.reset == 1
dns
```

6.  Select a packet and expand the TCP or UDP section to inspect its
    fields.

### Troubleshooting checklist

-   Is the server process running?
-   Is it listening on the expected IP and port?
-   Are client and server using the same protocol?
-   Is the destination IP correct?
-   Is a firewall blocking traffic?
-   Is the port already in use?
-   Is the server bound only to `127.0.0.1`? That address accepts
    local-machine traffic only.
-   Is the application waiting for a message boundary that was never
    sent?
-   For UDP, is the application handling missing, duplicated, or
    reordered datagrams?
-   For TCP, is the connection stuck in a state such as `SYN-SENT` or
    `CLOSE-WAIT`?

## 17. Security considerations

### TCP security

-   TCP does not encrypt application data.
-   Use TLS for confidentiality and server authentication.
-   Validate certificates and hostname identity.
-   Protect services from SYN floods and connection exhaustion.
-   Apply timeouts and connection limits.
-   Validate application input; reliable delivery does not make input
    trustworthy.

### UDP security

-   Source IP addresses can be spoofed in some network conditions.
-   UDP services can be abused for reflection and amplification attacks.
-   Avoid sending large responses to unauthenticated small requests.
-   Apply rate limits and request validation.
-   Do not trust a UDP packet just because its checksum is valid.
-   Use a secure protocol such as QUIC or DTLS where its security model
    fits.

### General facts

-   A checksum is not encryption.
-   A port number is not an authentication mechanism.
-   A successful TCP handshake does not prove a user is authorized.
-   Firewalls and network address translation can affect reachability.
-   Application-layer authentication and authorization are still
    necessary.

## 18. Common misconceptions and facts

  -----------------------------------------------------------------------
  Misconception                       Correct fact
  ----------------------------------- -----------------------------------
  TCP sends messages one by one       TCP provides a byte stream;
                                      applications define message framing

  UDP is always faster                Performance depends on application
                                      design and network conditions

  UDP has no checksum                 UDP has a checksum; IPv4 permits a
                                      zero checksum, IPv6 generally
                                      requires it

  TCP is secure by default            TCP does not encrypt data; use TLS

  UDP cannot be reliable              Applications and protocols built
                                      over UDP can implement reliability

  Every TCP close takes exactly four  A common graceful close uses four
  packets                             segments, but timing and packet
                                      combinations vary

  DNS only uses UDP                   DNS uses both UDP and TCP

  HTTP/3 uses TCP                     HTTP/3 uses QUIC over UDP

  TCP ACK means application saved the It acknowledges transport-level
  data                                receipt, not business-level
                                      processing

  One send equals one recv            Not guaranteed for TCP

  UDP has no connection concept at    UDP has no transport handshake, but
  all                                 APIs can associate a socket with a
                                      peer

  TCP prevents congestion             TCP congestion control responds to
  automatically in every sense        congestion; it cannot eliminate
                                      congestion
  -----------------------------------------------------------------------

### Important facts to remember

1.  TCP sequence numbers count bytes, not packets.
2.  TCP ACK numbers generally indicate the next expected byte.
3.  SYN and FIN each consume one sequence number.
4.  TCP's minimum header is 20 bytes.
5.  UDP's header is 8 bytes.
6.  TCP is full-duplex.
7.  UDP preserves datagram boundaries.
8.  TCP flow control and congestion control solve different problems.
9.  UDP applications should consider packet size and path MTU.
10. QUIC demonstrates that reliable, secure transport can be implemented
    over UDP.

## 19. Interview questions and answers

### Beginner

**1. What is TCP?**\
TCP is a connection-oriented transport protocol that provides reliable,
ordered byte-stream delivery.

**2. What is UDP?**\
UDP is a connectionless transport protocol that sends independent
datagrams without built-in delivery or ordering guarantees.

**3. What is the transport layer?**\
It provides process-to-process communication between applications on
different hosts.

**4. What is a port number?**\
A 16-bit number used to identify an application endpoint on a host.

**5. What is the main difference between TCP and UDP?**\
TCP provides a reliable ordered byte stream; UDP provides datagrams
without built-in reliability or ordering.

### Intermediate

**6. Explain the TCP three-way handshake.**\
SYN, SYN-ACK, ACK. The endpoints exchange and acknowledge initial
sequence numbers.

**7. Why does TCP use sequence numbers?**\
To identify byte positions, support ordering, acknowledgements, and
retransmission.

**8. What is an acknowledgement number?**\
It usually identifies the next byte the receiver expects.

**9. What is retransmission?**\
Sending data again when TCP infers that the original data was lost.

**10. What is flow control?**\
A mechanism that prevents a sender from overwhelming the receiver, using
the advertised receive window.

**11. What is congestion control?**\
Mechanisms that regulate sending to avoid overloading the network.

**12. What is the difference between `rwnd` and `cwnd`?**\
`rwnd` reflects receiver capacity; `cwnd` is the sender's
congestion-control limit.

**13. What is TIME_WAIT?**\
A TCP state used after active close to allow delayed segments to expire
and support reliable final acknowledgement.

**14. What is the TCP MSS?**\
The maximum TCP data size an endpoint indicates it can receive in a
segment.

**15. What is a TCP checksum?**\
A 16-bit error-detection field covering the TCP header and data plus a
pseudo-header.

### Advanced

**16. Why is TCP called a byte-stream protocol?**\
It delivers an ordered stream of bytes and does not preserve the
boundaries of individual application writes.

**17. What happens when a TCP segment is lost?**\
The sender may retransmit after a timeout or through a loss-recovery
mechanism triggered by acknowledgements or other signals.

**18. What is a zero window?**\
The receiver advertises that it currently has no buffer space for more
data.

**19. What is a SYN flood?**\
A denial-of-service attack that creates many incomplete TCP connection
attempts.

**20. Why can UDP be useful for real-time applications?**\
It avoids TCP's in-order stream delivery behavior; applications can
prioritize timely data and decide how to handle loss.

**21. Can UDP provide reliability?**\
Yes. An application protocol over UDP can implement acknowledgements,
retransmission, ordering, and congestion control.

**22. Why does DNS use TCP and UDP?**\
UDP is common for ordinary queries; TCP is used for zone transfers and
other cases including fallback.

**23. What is QUIC?**\
A modern transport protocol built over UDP that provides secure
connections, streams, reliability, and congestion control. HTTP/3 uses
QUIC.

**24. What is a socket?**\
An operating-system communication endpoint used by an application to
send and receive data.

**25. Does a TCP ACK prove that the server processed a request?**\
No. It confirms transport-level receipt of bytes, not application-level
completion.

## 20. Revision sheet

### TCP in 30 seconds

-   Connection-oriented.
-   Three-way handshake.
-   Reliable, ordered byte stream.
-   Sequence numbers and ACKs.
-   Retransmission for loss recovery.
-   Flow control with `rwnd`.
-   Congestion control with `cwnd`.
-   Minimum header: 20 bytes.
-   Commonly used by HTTP/1.1, HTTP/2, SSH, and many database protocols.

### UDP in 30 seconds

-   Connectionless.
-   Independent datagrams.
-   No built-in ACK, retransmission, ordering, flow control, or
    congestion control.
-   8-byte header.
-   Checksum for error detection.
-   Useful for DNS, real-time applications, multicast, and QUIC
    transport.

### Final comparison memory trick

``` text
TCP = Connection + Ordered stream + Reliability
UDP = Datagrams + Low overhead + Application-controlled behavior
```

### Practice tasks

-   [ ] Draw the TCP three-way handshake from memory.
-   [ ] Draw a normal TCP connection close.
-   [ ] Explain sequence number 1001 and ACK 1101.
-   [ ] Explain `rwnd` versus `cwnd`.
-   [ ] Draw and label TCP and UDP headers.
-   [ ] Run the TCP client/server Python programs.
-   [ ] Run the UDP client/server Python programs.
-   [ ] Capture both protocols in Wireshark.
-   [ ] Identify SYN, ACK, FIN, and RST packets.
-   [ ] Explain why TCP does not preserve message boundaries.
-   [ ] Explain why HTTP/3 uses QUIC over UDP.

## 21. References

Use standards and official documentation as the primary source of truth.

1.  **RFC 9293 --- Transmission Control Protocol (TCP), current base TCP
    specification**\
    https://www.rfc-editor.org/rfc/rfc9293\
    Replaces the original RFC 793 TCP specification.

2.  **RFC 768 --- User Datagram Protocol (UDP)**\
    https://www.rfc-editor.org/rfc/rfc768

3.  **RFC 1122 --- Requirements for Internet Hosts: Communication
    Layers**\
    https://www.rfc-editor.org/rfc/rfc1122

4.  **RFC 6298 --- Computing TCP's Retransmission Timer**\
    https://www.rfc-editor.org/rfc/rfc6298

5.  **RFC 5681 --- TCP Congestion Control**\
    https://www.rfc-editor.org/rfc/rfc5681

6.  **RFC 7323 --- TCP Extensions for High Performance**\
    https://www.rfc-editor.org/rfc/rfc7323

7.  **RFC 2018 --- TCP Selective Acknowledgment Options**\
    https://www.rfc-editor.org/rfc/rfc2018

8.  **RFC 9000 --- QUIC: A UDP-Based Multiplexed and Secure Transport**\
    https://www.rfc-editor.org/rfc/rfc9000

9.  **RFC 9114 --- HTTP/3**\
    https://www.rfc-editor.org/rfc/rfc9114

10. **IANA Service Name and Transport Protocol Port Number Registry**\
    https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml

11. **Python Socket Programming Documentation**\
    https://docs.python.org/3/library/socket.html

12. **Wireshark User's Guide**\
    https://www.wireshark.org/docs/wsug_html_chunked/

13. **Cloudflare Learning --- What is TCP?**\
    https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/

14. **Cloudflare Learning --- What is UDP?**\
    https://www.cloudflare.com/learning/ddos/glossary/user-datagram-protocol-udp/

------------------------------------------------------------------------

## Suggested repository structure

Keep the TCP and UDP notes separate from the repository's main README:

``` text
Networking-/
|
+-- README.md
|
+-- Transport-Layer/
|   |
|   +-- README.md
|   |
|   +-- 01-TCP-Complete-Notes.md
|   +-- 02-UDP-Complete-Notes.md
|   +-- 03-TCP-vs-UDP-Comparison.md
|   +-- 04-TCP-UDP-Interview-Questions.md
|   |
|   +-- Examples/
|       +-- Python/
|           +-- tcp_server.py
|           +-- tcp_client.py
|           +-- udp_server.py
|           +-- udp_client.py
|
+-- References/
    +-- RFC-Links.md
```

**Suggested commit message:**

``` bash
git add .
git commit -m "Add comprehensive TCP and UDP networking notes"
git push origin main
```

> **Study principle:** Understand the packet flow first, then the header
> fields, then the code. Do not memorize only definitions---be able to
> explain what happens when a packet is delayed, lost, duplicated, or
> received out of order.
