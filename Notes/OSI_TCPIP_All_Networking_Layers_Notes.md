# Computer Networking Layers --- Complete Notes with Examples and Flow Diagrams

> **Repository:**
> [Devputta/Networking-](https://github.com/Devputta/Networking-.git)\
> **Module:** Networking Fundamentals --- OSI Model, TCP/IP Model,
> Encapsulation and Protocols\
> **Level:** Beginner to interview preparation\
> **Maintainer:** DevPutta · Vibe Coder

------------------------------------------------------------------------

## Table of Contents

1.  What is a network?
2.  Why do we need networking layers?
3.  OSI model overview
4.  Layer 7 --- Application
5.  Layer 6 --- Presentation
6.  Layer 5 --- Session
7.  Layer 4 --- Transport
8.  Layer 3 --- Network
9.  Layer 2 --- Data Link
10. Layer 1 --- Physical
11. Complete OSI example: opening a website
12. TCP/IP model
13. OSI vs TCP/IP comparison
14. Encapsulation and decapsulation
15. Addressing at different layers
16. Devices at different layers
17. Protocols by layer
18. TCP and UDP in the layered model
19. Troubleshooting by layer
20. Practical commands and Wireshark filters
21. Interview questions and answers
22. Quick revision
23. References

------------------------------------------------------------------------

# 1. What is a network?

A **computer network** is a group of connected devices that exchange
information and share resources using agreed communication rules called
protocols.

Examples: - A laptop connected to a Wi-Fi router. - A phone accessing a
website over the internet. - Computers sharing files in an office. - A
server communicating with a database server. - Smart devices sending
sensor data to a cloud platform.

### Simple network diagram

``` text
 Laptop                 Wi-Fi Router              Internet
+---------+             +-------------+        +-------------+
| Browser | -- Wi-Fi -->| Router      |--------| Web server  |
+---------+             +-------------+        +-------------+
```

A network needs: - **Sender:** device or application that sends
information. - **Receiver:** device or application that receives
information. - **Medium:** cable, fibre, or radio waves. - **Protocol:**
rules for formatting and exchanging data. - **Addressing:** information
used to identify devices and applications.

## 1.1 Types of networks

  -----------------------------------------------------------------------
  Type              Full form         Typical scope     Example
  ----------------- ----------------- ----------------- -----------------
  PAN               Personal Area     Very short range  Bluetooth earbuds
                    Network                             

  LAN               Local Area        Home, office,     Office Ethernet
                    Network           building          

  WLAN              Wireless LAN      Local wireless    Home Wi-Fi
                                      network           

  CAN               Campus Area       Campus or         University
                    Network           organization      network

  MAN               Metropolitan Area City/metro area   City-wide network
                    Network                             

  WAN               Wide Area Network Large geographic  The internet
                                      area              
  -----------------------------------------------------------------------

**Note:** These labels describe network scope, not OSI layers.

------------------------------------------------------------------------

# 2. Why do we need networking layers?

Imagine sending a parcel to a friend in another city. Many tasks are
involved: 1. Prepare and pack the item. 2. Add the recipient's address.
3. Choose a delivery service. 4. Move it through local and long-distance
transport. 5. Deliver it to the correct building. 6. Hand it to the
recipient.

Networking also has multiple jobs. Instead of putting every
responsibility into one huge protocol, networking is organized into
layers. Each layer has a defined role and works with the layers above
and below it.

### Benefits of layers

-   **Modularity:** each layer has a focused responsibility.
-   **Interoperability:** different vendors can communicate using common
    standards.
-   **Troubleshooting:** faults can be isolated by layer.
-   **Maintainability:** one technology can change without redesigning
    every other layer.
-   **Standardization:** protocols define how systems interact.

### Layer communication idea

``` text
Sender device                         Receiver device

Application  -----------------------> Application
     |                                      ^
Transport    -----------------------> Transport
     |                                      ^
Network      -----------------------> Network
     |                                      ^
Data Link    -----------------------> Data Link
     |                                      ^
Physical     ===== transmission =====> Physical
```

The diagram is conceptual. On the sender, data moves down the stack; on
the receiver, it moves up.

------------------------------------------------------------------------

# 3. OSI model overview

OSI means **Open Systems Interconnection**. It is a seven-layer
reference model used to understand and describe network communication.

## 3.1 The seven layers

``` text
+--------------------------------------------+
| 7. APPLICATION  | Network services to apps |
+--------------------------------------------+
| 6. PRESENTATION | Data format, encryption  |
+--------------------------------------------+
| 5. SESSION      | Dialog/session control   |
+--------------------------------------------+
| 4. TRANSPORT    | Process-to-process data  |
+--------------------------------------------+
| 3. NETWORK      | Logical addressing/routes|
+--------------------------------------------+
| 2. DATA LINK    | Frames and local delivery|
+--------------------------------------------+
| 1. PHYSICAL     | Bits and signals         |
+--------------------------------------------+
```

### Memory trick

From Layer 7 down to Layer 1:

**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

  -------------------------------------------------------------------------
                  Layer Name             Data unit        Main
                                         (common term)    responsibility
  --------------------- ---------------- ---------------- -----------------
                      7 Application      Data             Network services
                                                          for applications

                      6 Presentation     Data             Representation,
                                                          encoding,
                                                          encryption,
                                                          compression

                      5 Session          Data             Dialog and
                                                          session
                                                          coordination

                      4 Transport        Segment (TCP) /  End-to-end
                                         Datagram (UDP)   transport between
                                                          processes

                      3 Network          Packet           Logical
                                                          addressing and
                                                          routing

                      2 Data Link        Frame            Local-link
                                                          delivery and MAC
                                                          addressing

                      1 Physical         Bits             Signals over
                                                          physical medium
  -------------------------------------------------------------------------

**Important:** The OSI model is a conceptual model. Real protocol stacks
do not always map one-to-one to these seven layers.

------------------------------------------------------------------------

# 4. Layer 7 --- Application Layer

`<badge color="info">`{=html}Layer 7`</badge>`{=html} **Application
layer**

The application layer provides network services that applications use.
It is the layer closest to the user.

It does not mean the browser's buttons or screen are themselves all
Layer 7. It means the network protocols used by applications are
described here.

### Responsibilities

-   Provides services for web browsing, email, file transfer, name
    resolution, and remote access.
-   Defines application request and response formats.
-   Identifies operations such as requesting a web page or looking up a
    domain name.
-   Allows applications to communicate through network protocols.

### Common protocols

  Protocol   Purpose                         Common port / transport
  ---------- ------------------------------- -------------------------
  HTTP       Web communication               TCP 80 commonly
  HTTPS      HTTP protected with TLS         TCP 443 commonly
  DNS        Domain name lookup              UDP/TCP 53
  FTP        File transfer                   TCP 21 control
  SFTP       File transfer over SSH          TCP 22
  SMTP       Sending email                   TCP 25 / 587 commonly
  IMAP       Accessing email                 TCP 143 / 993
  POP3       Retrieving email                TCP 110 / 995
  SSH        Secure remote login             TCP 22
  DHCP       Automatic IP configuration      UDP 67/68
  SNMP       Network monitoring/management   UDP 161 commonly
  NTP        Clock synchronization           UDP 123

Ports are conventional defaults. A service can be configured to use
another port.

### Example: opening a website

You type:

``` text
https://example.com
```

The browser uses application protocols: - DNS to resolve the domain
name. - HTTP to describe the web request and response. - HTTPS means
HTTP is protected using TLS.

Simplified request:

``` http
GET / HTTP/1.1
Host: example.com
```

A server may respond with:

``` http
HTTP/1.1 200 OK
Content-Type: text/html
```

These are illustrative HTTP/1.1 messages. HTTP/2 and HTTP/3 use
different on-the-wire framing.

### Application layer flow

``` text
User enters website address
          |
          v
+------------------------+
| Browser / application  |
+------------------------+
          |
          v
+------------------------+
| DNS lookup             |
| example.com -> IP      |
+------------------------+
          |
          v
+------------------------+
| HTTP request           |
| GET /                  |
+------------------------+
```

### Real-world example

When you send an email: 1. Your email application creates a message. 2.
SMTP may submit it to a mail server. 3. The receiving user accesses it
using IMAP or POP3.

### Key facts

-   Application protocols define the meaning and structure of messages.
-   DNS is an application-layer protocol, even though it helps other
    applications find addresses.
-   HTTP is not the same thing as TCP; HTTP is an application protocol
    that can use different transports.
-   HTTPS is HTTP protected by TLS.

------------------------------------------------------------------------

# 5. Layer 6 --- Presentation Layer

`<badge color="info">`{=html}Layer 6`</badge>`{=html} **Presentation
layer**

The presentation layer is concerned with how information is represented
so that systems can interpret it consistently.

Think of it as the **data-format and representation layer** in the OSI
model.

### Responsibilities

1.  **Data translation / encoding:** represents information in a format
    understood by communicating systems.
2.  **Character encoding:** represents text using formats such as UTF-8.
3.  **Serialization:** converts structured data into a form suitable for
    transmission or storage.
4.  **Compression:** reduces data size.
5.  **Encryption / decryption:** protects confidentiality in a
    communication system.

In real Internet stacks, these functions are often implemented by
application libraries, data formats, or security protocols rather than
one separate OSI layer.

### Examples

  Technology   Role
  ------------ --------------------------------------------------------
  UTF-8        Character encoding
  JSON         Structured data representation
  XML          Structured data representation
  JPEG / PNG   Image formats
  MP3 / AAC    Audio formats
  gzip         Compression
  TLS          Cryptographic protection for application communication

### Example: JSON data

An application has this logical object:

``` json
{
  "name": "DevPutta",
  "role": "Vibe Coder",
  "active": true
}
```

Serialization represents the object as bytes that can be transmitted.
The receiver parses those bytes to reconstruct the data structure.

### Encoding example

The character `A` has Unicode code point U+0041. In UTF-8 it is
represented by the byte:

``` text
A
|
v
Unicode code point U+0041
|
v
UTF-8 byte: 0x41
|
v
Binary: 01000001
```

A multi-byte character can require more than one UTF-8 byte.

### Compression example

``` text
Original data:  AAAAAAAAAABBBBBBBBBB
       |
       v
Compression
       |
       v
Compact representation (illustrative)
       |
       v
Send fewer bytes
       |
       v
Receiver decompresses
```

Compression algorithms do not always reduce every input.
Already-compressed data may not become smaller.

### Encryption example

``` text
Readable data
     |
     v
Encryption using cryptographic keys
     |
     v
Ciphertext (not readable as original message)
     |
     v
Network transmission
     |
     v
Authorized decryption
     |
     v
Readable data
```

TLS performs cryptographic operations to protect application traffic. In
the practical Internet stack, TLS is usually considered between
application protocols and transport, not as a literal standalone OSI
Layer 6 protocol.

### Key facts

-   Encoding is not encryption.
-   Base64 is an encoding scheme, not encryption.
-   Compression reduces size; encryption protects confidentiality.
-   TLS provides encryption and authentication properties when correctly
    configured.

------------------------------------------------------------------------

# 6. Layer 5 --- Session Layer

`<badge color="info">`{=html}Layer 5`</badge>`{=html} **Session layer**

The session layer is responsible, conceptually, for establishing,
managing, coordinating, and ending communication sessions between
applications.

A session is an organized period of interaction between communicating
parties.

### Responsibilities

-   Establishing and ending a dialog.
-   Managing dialog control.
-   Coordinating communication.
-   Providing synchronization points or checkpoints in some systems.
-   Supporting recovery of a long exchange where the application
    protocol provides it.

In modern Internet applications, session behavior is usually implemented
in application protocols, frameworks, and libraries rather than a
distinct OSI Layer 5 protocol.

### Example: user login session

``` text
User opens application
         |
         v
Enter username and password
         |
         v
Server validates credentials
         |
         v
Session established
         |
         v
User requests multiple pages
         |
         v
Session identifier / token associates requests
         |
         v
User logs out / session expires
         |
         v
Session ends
```

A web session may use a cookie containing a session identifier. The
server stores or validates the associated session state. The cookie
itself is an HTTP mechanism, not a dedicated OSI Layer 5 protocol.

### Example: online meeting

A meeting application may: - Establish a meeting. - Track
participants. - Manage who is speaking. - Recover or renegotiate after a
temporary interruption. - End the meeting.

These behaviors are generally handled by application-specific protocols
and services.

### Dialog modes (conceptual)

-   **Simplex:** communication in one direction.
-   **Half-duplex:** both directions, but not simultaneously.
-   **Full-duplex:** both directions simultaneously.

These are communication modes, not exclusive functions of OSI Layer 5.
TCP supports full-duplex byte streams.

### Key facts

-   Session management is often handled by applications in modern
    networks.
-   A login session is not the same as a TCP connection.
-   One TCP connection can carry many application requests or sessions,
    depending on the application protocol.
-   A session can survive reconnecting by using application-level state,
    but TCP itself does not preserve an application login session.

------------------------------------------------------------------------

# 7. Layer 4 --- Transport Layer

`<badge color="success">`{=html}Layer 4`</badge>`{=html} **Transport
layer**

The transport layer provides communication between application processes
on different hosts.

The main Internet transport protocols are: - **TCP:** reliable, ordered
byte-stream service. - **UDP:** connectionless datagram service.

### Responsibilities

-   Process-to-process delivery.
-   Source and destination port numbers.
-   Multiplexing and demultiplexing application traffic.
-   Segmentation and reassembly for TCP.
-   Reliability and ordering in TCP.
-   Flow control and congestion control in TCP.

### TCP example

A browser connects to a web server:

``` text
Client laptop                         Web server
192.0.2.10:51500                      203.0.113.20:443
       |                                    |
       |---------- TCP connection -------->|
       |                                    |
       |---------- HTTP data -------------->|
       |<--------- HTTP response -----------|
```

The port numbers identify the application endpoints. The client port is
often an ephemeral port.

### TCP three-way handshake

``` text
Client                                  Server
  |                                       |
  |---------- SYN ----------------------->|
  |<--------- SYN + ACK ------------------|
  |---------- ACK ----------------------->|
  |                                       |
  |          ESTABLISHED                  |
```

### UDP example

A DNS client sends a query:

``` text
Client                                  DNS resolver
  |                                       |
  |------- UDP query, port 53 ---------->|
  |<------ UDP response -----------------|
```

A UDP application must be prepared for loss, delay, duplication, and
reordering if those are possible in its environment.

### TCP vs UDP

  -----------------------------------------------------------------------
  Feature                 TCP                     UDP
  ----------------------- ----------------------- -----------------------
  Connection              Connection-oriented     Connectionless

  Data model              Byte stream             Datagram

  Reliability             Built-in retransmission No built-in
                                                  retransmission

  Ordering                In order                Not guaranteed

  Header minimum          20 bytes                8 bytes

  Flow control            Yes                     No built-in flow
                                                  control

  Congestion control      Yes                     No built-in transport
                                                  congestion control

  Examples                SSH, HTTP/1.1, HTTP/2   DNS queries, NTP, many
                                                  real-time apps
  -----------------------------------------------------------------------

### TCP header (simplified)

``` text
+----------------------+----------------------+
| Source Port          | Destination Port     |
+----------------------+----------------------+
| Sequence Number                             |
+---------------------------------------------+
| Acknowledgment Number                       |
+----------------------+----------------------+
| Header Length / Flags | Window Size          |
+----------------------+----------------------+
| Checksum             | Urgent Pointer        |
+---------------------------------------------+
| Options (optional)                          |
+---------------------------------------------+
| Application bytes                           |
+---------------------------------------------+
```

### UDP header

``` text
+----------------------+----------------------+
| Source Port          | Destination Port     |
+----------------------+----------------------+
| Length               | Checksum             |
+----------------------+----------------------+
| Application data                            |
+---------------------------------------------+
```

### Important transport facts

-   A port number is 16 bits.
-   TCP numbers bytes, not application messages.
-   TCP ACK numbers generally identify the next expected byte.
-   UDP preserves datagram boundaries.
-   TCP acknowledgement means transport-level receipt, not necessarily
    that the application has completed its work.
-   QUIC runs over UDP but provides reliability, congestion control, and
    secure streams at the QUIC layer.

For deeper TCP and UDP notes, see the companion file:
`01-TCP-UDP-Complete-Notes.md` (or your repository's equivalent TCP/UDP
notes).

------------------------------------------------------------------------

# 8. Layer 3 --- Network Layer

`<badge color="info">`{=html}Layer 3`</badge>`{=html} **Network layer**

The network layer handles logical addressing and moving packets between
different networks.

In the Internet protocol suite, IP is the central network-layer
protocol.

### Responsibilities

-   Logical addressing using IPv4 or IPv6.
-   Routing packets between networks.
-   Selecting a next hop.
-   Packet forwarding.
-   Handling packet lifetime / hop limit.
-   Supporting fragmentation behavior as defined by the IP version (IPv4
    routers may fragment; IPv6 routers do not fragment packets).

### IPv4 address example

``` text
192.168.1.10
```

An IPv4 address is 32 bits, normally written as four decimal octets.

### IPv6 address example

``` text
2001:db8:1234::10
```

An IPv6 address is 128 bits and is written in hexadecimal groups.

### IP packet diagram (simplified)

``` text
+---------------------------------------------+
| IP header                                   |
| Source IP:      192.0.2.10                  |
| Destination IP: 203.0.113.20                |
| TTL / Hop Limit, protocol, other fields     |
+---------------------------------------------+
| Transport segment / datagram                |
+---------------------------------------------+
```

### Routing example

Suppose a laptop wants to contact a server outside its local network.

``` text
Laptop             Home router        ISP router          Server
192.168.1.10       192.168.1.1                            203.0.113.20
   |                    |                  |                   |
   |-- packet --------->|                  |                   |
   |                    |-- forward ------>|                   |
   |                    |                  |-- forward ------>|
   |                    |                  |                   |
```

Routers inspect the destination IP address and use their routing tables
to choose where to forward packets.

### What is a default gateway?

A default gateway is the router a host sends packets to when the
destination is not on a directly connected network and no more specific
route applies.

Example: - Laptop: `192.168.1.10/24` - Default gateway: `192.168.1.1` -
Remote server: `203.0.113.20`

The laptop sends the packet to its router for onward routing.

### TTL / Hop Limit

-   IPv4 uses **TTL** (Time To Live).
-   IPv6 uses **Hop Limit**.
-   The value is reduced by routers as the packet is forwarded.
-   This prevents packets from circulating forever due to routing loops.

### Important Layer 3 protocols

  Protocol            Purpose
  ------------------- -----------------------------------------------
  IPv4                Internet Protocol version 4
  IPv6                Internet Protocol version 6
  ICMP                Error reporting and diagnostics
  IPsec               Security architecture for IP traffic
  Routing protocols   Exchange routing information (e.g. OSPF, BGP)

**Clarification:** OSPF and BGP are routing protocols that help routers
build routing information. They are not the same thing as IP packet
forwarding.

### ICMP example: ping

`ping` commonly uses ICMP Echo Request and Echo Reply messages.

``` text
Computer A                         Computer B
    |                                  |
    |------ ICMP Echo Request -------->|
    |<----- ICMP Echo Reply -----------|
    |                                  |
    |      Ping response received      |
```

Ping can fail even when a service works, because firewalls may block
ICMP. Ping success also does not prove that a particular TCP port is
open.

### Key facts

-   IP provides best-effort packet delivery.
-   IP does not guarantee delivery, ordering, or retransmission.
-   Routers operate primarily at Layer 3.
-   IP addresses identify network-layer endpoints/interfaces, not
    applications.
-   Ports belong to the transport layer, not the network layer.

------------------------------------------------------------------------

# 9. Layer 2 --- Data Link Layer

`<badge color="info">`{=html}Layer 2`</badge>`{=html} **Data Link
layer**

The data link layer handles delivery across a local link or network
segment. It organizes bits into frames and uses link-layer addressing
such as Ethernet MAC addresses.

### Responsibilities

-   Framing.
-   Local-link addressing.
-   Media access control.
-   Error detection (for example, Ethernet FCS).
-   VLAN tagging in Ethernet.
-   Link-level delivery between directly connected devices.

### MAC address example

``` text
A4:5E:60:12:34:56
```

A traditional Ethernet MAC address is 48 bits and is usually displayed
as six hexadecimal octets.

### Ethernet frame (simplified)

``` text
+---------------------------------------------+
| Destination MAC address                     |
+---------------------------------------------+
| Source MAC address                          |
+---------------------------------------------+
| EtherType / Length                          |
+---------------------------------------------+
| Payload (often an IP packet)                |
+---------------------------------------------+
| Frame Check Sequence (FCS)                  |
+---------------------------------------------+
```

### MAC address vs IP address

  -----------------------------------------------------------------------
  MAC address                         IP address
  ----------------------------------- -----------------------------------
  Link-layer address                  Network-layer address

  Used for local-link frame delivery  Used for routing across networks

  Ethernet MAC commonly 48 bits       IPv4 32 bits; IPv6 128 bits

  Used by switches for frame          Used by routers for packet
  forwarding                          forwarding
  -----------------------------------------------------------------------

### Example: laptop sends data to a local router

Assume: - Laptop IP: `192.168.1.10` - Router IP: `192.168.1.1` - Laptop
MAC: `AA:AA:AA:AA:AA:AA` - Router MAC: `BB:BB:BB:BB:BB:BB`

The laptop needs the router's MAC address to send an Ethernet frame to
the router. In IPv4, ARP can resolve the next-hop IPv4 address to a
link-layer address on the local network.

``` text
Laptop                         Local network
  |                                  |
  |-- ARP: who has 192.168.1.1? ---->|
  |<-- ARP: 192.168.1.1 is BB:... ---|
  |                                  |
  |-- Ethernet frame to BB:... ------> Router
```

For IPv6, Neighbor Discovery (NDP), using ICMPv6, performs related
neighbor and router discovery functions; IPv6 does not use ARP.

### Switch operation

A Layer 2 Ethernet switch learns source MAC addresses and the ports on
which they appear. It uses its MAC address table to forward known
unicast frames toward the appropriate port.

``` text
PC A ----\
          \       +----------------+
PC B ------+------| Ethernet switch|------ PC C
          /       +----------------+
Printer --/
```

A switch does not normally route between IP subnets unless it is a
multilayer switch performing Layer 3 routing.

### VLAN

A VLAN (Virtual LAN) logically separates a switched network into
different Layer 2 broadcast domains.

Example:

``` text
                 Managed switch
                +---------------+
 VLAN 10 -------| Ports 1,2      |---- Finance PCs
 VLAN 20 -------| Ports 3,4      |---- Guest PCs
                +---------------+
```

VLANs improve logical separation and administration. Communication
between different VLANs normally requires Layer 3 routing.

### Common Layer 2 technologies

-   Ethernet (IEEE 802.3).
-   Wi-Fi MAC functions (IEEE 802.11).
-   VLAN tagging (IEEE 802.1Q).
-   PPP.
-   ARP is used to resolve IPv4 addresses to link-layer addresses on a
    local link; it is often discussed alongside Layer 2/Layer 3 because
    it connects those functions.

### Key facts

-   Switches commonly forward Ethernet frames using MAC address tables.
-   MAC addresses are used for local-link delivery; routers replace
    link-layer framing at each routed hop.
-   Ethernet FCS detects frame corruption; it does not repair the frame.
-   A MAC address is not a reliable proof of a device's identity because
    addresses can be changed or spoofed.

------------------------------------------------------------------------

# 10. Layer 1 --- Physical Layer

`<badge color="info">`{=html}Layer 1`</badge>`{=html} **Physical layer**

The physical layer transmits raw bits across a physical medium using
electrical, optical, or radio signals.

### Responsibilities

-   Defines electrical, optical, and radio characteristics.
-   Defines connectors and pin layouts.
-   Defines signal timing and bit transmission.
-   Defines data rates and physical media.
-   Converts bits into signals and signals back into bits.

### Transmission media

  Medium                Example                         How signals travel
  --------------------- ------------------------------- --------------------
  Twisted-pair copper   Cat5e / Cat6 Ethernet           Electrical signals
  Fibre optic           Single-mode / multimode fibre   Light pulses
  Wireless              Wi-Fi                           Radio waves
  Coaxial cable         Cable broadband                 Electrical signals

### Physical layer diagram

``` text
Computer A                                  Computer B
+-----------+                              +-----------+
| Network   |                              | Network   |
| interface |                              | interface |
+-----------+                              +-----------+
      |                                          ^
      | Electrical / optical / radio signal     |
      +==========================================+
                  Transmission medium
```

### Example: Ethernet cable

A computer sends bits through its network interface. The interface
encodes the bits into electrical signals that travel through copper
cable. The receiving interface detects and decodes those signals.

### Example: Wi-Fi

A laptop's wireless adapter sends radio signals to an access point. The
access point receives the signal and processes the wireless frames.

### Common physical devices

-   Repeater.
-   Hub (legacy device).
-   Cables and connectors.
-   Transceivers.
-   Antennas.
-   Fibre-optic modules.

### Common problems

-   Damaged cable.
-   Loose connector.
-   Weak Wi-Fi signal.
-   Radio interference.
-   Faulty network adapter.
-   Incorrect cable or transceiver type.
-   Speed/duplex negotiation issues.

### Key facts

-   Physical layer deals with bits and signals, not IP addresses.
-   A hub repeats signals; it does not learn MAC addresses.
-   A repeater regenerates or reshapes signals.
-   Fibre carries light, not electrical Ethernet signals along the fibre
    itself.

------------------------------------------------------------------------

# 11. Complete OSI example: opening a website

Let's follow one practical example.

A user opens:

``` text
https://example.com
```

### Step 1 --- Application (Layer 7)

The browser needs the server's address and needs to request a web
resource. - DNS resolves the domain name. - The browser creates an HTTP
request.

### Step 2 --- Presentation (Layer 6 concept)

Data is represented as bytes. TLS provides cryptographic protection for
HTTPS. In real Internet stacks, TLS sits above TCP or is integrated into
QUIC for HTTP/3.

### Step 3 --- Session (Layer 5 concept)

The application manages its logical interaction, authentication state,
cookies, and related session behavior. This is normally implemented by
application protocols and frameworks.

### Step 4 --- Transport (Layer 4)

The application communicates using a transport: - HTTP/1.1 or HTTP/2
commonly uses TCP. - HTTP/3 uses QUIC over UDP.

TCP or QUIC provides the appropriate transport behavior for the chosen
protocol.

### Step 5 --- Network (Layer 3)

IP adds source and destination IP information. Routers forward packets
toward the destination.

### Step 6 --- Data Link (Layer 2)

The IP packet is carried inside a frame for the current link, such as
Ethernet or Wi-Fi. The frame uses local-link addressing.

### Step 7 --- Physical (Layer 1)

The frame is transmitted as signals through cable, fibre, or radio.

### Full flow diagram

``` text
USER
 |
 v
+-------------------------------+
| L7 APPLICATION                |
| Browser creates HTTP request  |
| DNS resolves domain           |
+-------------------------------+
 |
 v
+-------------------------------+
| L6 PRESENTATION (concept)     |
| Data representation / TLS     |
+-------------------------------+
 |
 v
+-------------------------------+
| L5 SESSION (concept)          |
| Application dialog/session    |
+-------------------------------+
 |
 v
+-------------------------------+
| L4 TRANSPORT                  |
| TCP segment or UDP datagram   |
| Ports identify app endpoints  |
+-------------------------------+
 |
 v
+-------------------------------+
| L3 NETWORK                    |
| IP packet and routing         |
+-------------------------------+
 |
 v
+-------------------------------+
| L2 DATA LINK                  |
| Ethernet / Wi-Fi frame        |
| Local MAC addressing          |
+-------------------------------+
 |
 v
+-------------------------------+
| L1 PHYSICAL                   |
| Bits encoded as signals       |
+-------------------------------+
 |
 v
NETWORK
 |
 v
RECEIVER processes data upward
L1 -> L2 -> L3 -> L4 -> L5 -> L6 -> L7
 |
 v
WEB SERVER APPLICATION
```

The seven-layer diagram is a teaching model. Actual HTTPS traffic does
not necessarily have seven separate protocol headers. TLS and
application session functions are commonly implemented across the
application/transport boundary.

------------------------------------------------------------------------

# 12. TCP/IP model

The TCP/IP model describes the protocol architecture used by the
Internet. It is commonly represented as four layers.

``` text
+--------------------------------------+
| APPLICATION                          |
| HTTP, DNS, SMTP, SSH, DHCP, etc.     |
+--------------------------------------+
| TRANSPORT                            |
| TCP, UDP                             |
+--------------------------------------+
| INTERNET                             |
| IPv4, IPv6, ICMP                     |
+--------------------------------------+
| NETWORK ACCESS / LINK                |
| Ethernet, Wi-Fi, physical media      |
+--------------------------------------+
```

Some textbooks use a five-layer teaching model by splitting the Link
layer into Data Link and Physical.

## 12.1 Application layer

Combines many responsibilities that OSI separates into Application,
Presentation, and Session.

Examples: - HTTP / HTTPS. - DNS. - SMTP. - SSH. - DHCP. - Application
data formats and security libraries.

## 12.2 Transport layer

Provides process-to-process communication.

Examples: - TCP. - UDP. - QUIC is commonly described as a transport
protocol built over UDP.

## 12.3 Internet layer

Provides logical addressing and packet forwarding between networks.

Examples: - IPv4. - IPv6. - ICMP.

## 12.4 Network Access / Link layer

Handles local-link delivery and transmission over the medium.

Examples: - Ethernet. - Wi-Fi. - Fibre and copper physical technologies.

------------------------------------------------------------------------

# 13. OSI vs TCP/IP comparison

  OSI layer        TCP/IP layer            Example
  ---------------- ----------------------- ---------------------------------------
  7 Application    Application             HTTP, DNS
  6 Presentation   Application             TLS, JSON, UTF-8 (conceptual mapping)
  5 Session        Application             Application session/dialog behavior
  4 Transport      Transport               TCP, UDP
  3 Network        Internet                IPv4, IPv6
  2 Data Link      Network Access / Link   Ethernet, Wi-Fi MAC
  1 Physical       Network Access / Link   Copper, fibre, radio

### Main differences

  -----------------------------------------------------------------------
  OSI model                           TCP/IP model
  ----------------------------------- -----------------------------------
  Seven layers                        Commonly four layers

  Reference model                     Practical protocol architecture

  Separates Session and Presentation  Their functions are generally
                                      grouped into Application

  Separates Data Link and Physical    Commonly groups them as Link /
                                      Network Access

  Useful for teaching and             Used to describe Internet protocol
  troubleshooting                     architecture
  -----------------------------------------------------------------------

### Five-layer teaching model

Many networking courses teach this practical five-layer model:

1.  Application
2.  Transport
3.  Network
4.  Data Link
5.  Physical

It combines OSI Layers 5--7 into Application but keeps Data Link and
Physical separate.

------------------------------------------------------------------------

# 14. Encapsulation and decapsulation

**Encapsulation** happens as data moves down the sender's protocol
stack. Each layer adds control information, typically a header.

**Decapsulation** happens at the receiver as each layer processes and
removes its corresponding control information.

### Encapsulation flow

``` text
Application data
       |
       v
+-----------------------+
| TCP header | Data     |  Segment
+-----------------------+
       |
       v
+-----------------------+
| IP header | Segment   |  Packet
+-----------------------+
       |
       v
+-----------------------+
| Frame header | Packet |
| Frame trailer         |  Frame
+-----------------------+
       |
       v
Bits / signals on medium
```

### Decapsulation flow

``` text
Bits / signals
      |
      v
Read frame and check link layer
      |
      v
Extract IP packet
      |
      v
Read IP header and deliver transport data
      |
      v
Read TCP/UDP header and deliver to socket
      |
      v
Application receives data
```

### Example with actual conceptual values

Suppose a client sends the text `HELLO` to a server.

``` text
Application:
"HELLO"

Transport (TCP):
[TCP src=51500 dst=443][HELLO]

Network (IPv4):
[IP src=192.0.2.10 dst=203.0.113.20]
[TCP header][HELLO]

Data Link (Ethernet):
[MAC src=AA:AA... dst=BB:BB...]
[IP header][TCP header][HELLO][FCS]
```

The actual packet contains binary fields and may include more
headers/options. The diagram is simplified.

### Important point about routers

At each routed hop: - The Layer 2 frame for the outgoing link is
removed. - The IP packet is examined and forwarded. - A new Layer 2
frame is created for the next link.

The source and destination IP addresses usually remain end-to-end,
although NAT or other network functions may change them. Link-layer
source and destination addresses change at each routed hop.

------------------------------------------------------------------------

# 15. Addressing at different layers

Different layers use different identifiers.

  ----------------------------------------------------------------------------
  Layer             Identifier        Example               Purpose
  ----------------- ----------------- --------------------- ------------------
  Application       Name / URL /      `example.com`         Identifies
                    application                             service/resource
                    identifier                              

  Transport         Port              TCP 443               Identifies
                                                            application
                                                            endpoint

  Network           IP address        `203.0.113.20`        Identifies
                                                            network-layer
                                                            destination

  Data Link         MAC address       `AA:BB:CC:DD:EE:FF`   Local-link
                                                            delivery

  Physical          Signal / bit      Electrical or optical Carries bits
                    representation    signal                
  ----------------------------------------------------------------------------

### How these identifiers work together

``` text
URL / domain: example.com
       |
       v
DNS resolves domain to IP address
       |
       v
IP address: 203.0.113.20
       |
       v
Transport port: TCP 443
       |
       v
Next-hop MAC address found on local link
       |
       v
Frame transmitted as signals
```

**Important:** A remote server's MAC address is not normally sent across
the entire Internet. The sender uses the MAC address of its local next
hop (often the default gateway).

------------------------------------------------------------------------

# 16. Devices at different layers

  -----------------------------------------------------------------------
  Device                  Typical layer           Main job
  ----------------------- ----------------------- -----------------------
  Hub                     Layer 1                 Repeats incoming
                                                  signals

  Repeater                Layer 1                 Regenerates signals

  Ethernet switch         Layer 2                 Forwards frames using
                                                  MAC table

  Wireless access point   Layer 2 (common view)   Bridges wireless
                                                  clients to a LAN

  Router                  Layer 3                 Forwards IP packets
                                                  between networks

  Layer 3 switch          Layers 2 and 3          Switching and IP
                                                  routing

  Firewall                Varies                  Filters traffic; may
                                                  inspect L3/L4 or
                                                  application data

  Load balancer           Varies                  Distributes traffic at
                                                  L4 or L7, depending on
                                                  type
  -----------------------------------------------------------------------

### Hub vs switch vs router

``` text
HUB (Layer 1)
Receives signal -> repeats it out other ports

SWITCH (Layer 2)
Reads destination MAC -> forwards frame to selected port

ROUTER (Layer 3)
Reads destination IP -> selects next hop / outgoing interface
```

A device can operate across multiple layers. The table gives common
roles, not strict limitations.

------------------------------------------------------------------------

# 17. Protocols by layer

This table is a useful study guide. Some protocols span or are mapped
differently depending on the model and textbook.

  -----------------------------------------------------------------------
  OSI layer               Protocols /             Purpose
                          technologies            
  ----------------------- ----------------------- -----------------------
  Application             HTTP, DNS, SMTP, SSH,   Application network
                          DHCP, FTP               services

  Presentation            TLS, UTF-8, JSON, JPEG, Data representation and
  (conceptual)            gzip                    protection

  Session (conceptual)    Application session     Session/dialog
                          mechanisms, RPC dialog  coordination
                          management              

  Transport               TCP, UDP                Process-to-process
                                                  transport

  Network                 IPv4, IPv6, ICMP, IPsec Addressing, routing,
                                                  diagnostics, IP
                                                  security

  Data Link               Ethernet, Wi-Fi MAC,    Frames and local-link
                          PPP, 802.1Q             delivery

  Physical                Copper, fibre, radio    Bit transmission
                          signalling              
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 18. TCP and UDP in the layered model

TCP and UDP both sit at the transport layer.

### TCP path

``` text
Browser / application
        |
        v
HTTP data
        |
        v
TCP
- source and destination ports
- sequence numbers
- acknowledgements
- retransmission
        |
        v
IP
        |
        v
Ethernet / Wi-Fi
        |
        v
Physical signals
```

### UDP path

``` text
DNS / real-time application
        |
        v
Application message
        |
        v
UDP
- source and destination ports
- length
- checksum
        |
        v
IP
        |
        v
Ethernet / Wi-Fi
        |
        v
Physical signals
```

### What happens when a packet is lost?

**TCP:** TCP can detect loss through its recovery mechanisms and
retransmit data. The receiving application gets an ordered byte stream.

**UDP:** UDP itself does not retransmit. The application may ignore the
loss, conceal it, or implement its own recovery.

### Example choices

  -----------------------------------------------------------------------
  Scenario                Common choice           Why
  ----------------------- ----------------------- -----------------------
  Secure shell            TCP                     Reliable ordered stream

  HTTP/1.1                TCP                     Stream-based transport

  HTTP/2                  TCP                     Stream-based transport

  DNS ordinary query      UDP commonly            Small request/response
                                                  overhead

  Voice/video media       UDP commonly            Timeliness can matter
                                                  more than late
                                                  retransmission

  HTTP/3                  QUIC over UDP           QUIC supplies secure
                                                  reliable streams and
                                                  congestion control
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 19. Troubleshooting by layer

A useful troubleshooting method is to start with the physical connection
and move upward. This is often called a bottom-up approach.

## Layer 1 --- Physical checks

Questions: - Is the cable connected? - Is the Wi-Fi adapter enabled? -
Are link lights on? - Is signal strength adequate? - Is the network
adapter working?

Commands (Windows):

``` powershell
Get-NetAdapter
```

## Layer 2 --- Data Link checks

Questions: - Is the device connected to the correct Wi-Fi or VLAN? - Is
the switch port up? - Is the MAC address learned? - Is there an Ethernet
duplex or link issue?

Commands:

``` powershell
getmac
ipconfig /all
```

## Layer 3 --- Network checks

Questions: - Does the device have a valid IP address? - Is the subnet
mask/prefix correct? - Is the default gateway correct? - Can it reach
the gateway? - Is routing working?

Commands:

``` powershell
ipconfig
ping 192.168.1.1
tracert 8.8.8.8
route print
```

## Layer 4 --- Transport checks

Questions: - Is the destination port reachable? - Is the server
listening? - Is a firewall blocking TCP/UDP? - Is the connection being
reset or timing out?

Commands:

``` powershell
Test-NetConnection example.com -Port 443
netstat -ano
```

`Test-NetConnection -Port` tests TCP connectivity; it does not test UDP
service availability.

## Layers 5--7 --- Session, Presentation, Application

Questions: - Is the application session expired? - Is authentication
failing? - Is TLS certificate validation failing? - Is the data format
invalid? - Is the application server returning an error? - Is DNS
returning the expected address?

Commands:

``` powershell
nslookup example.com
curl -I https://example.com
```

### Troubleshooting flowchart

``` text
START
  |
  v
Physical link available?
  | No
  +----> Check cable / Wi-Fi / adapter
  |
 Yes
  v
Valid local network configuration?
  | No
  +----> Check DHCP / IP / subnet
  |
 Yes
  v
Can reach default gateway?
  | No
  +----> Check VLAN / Wi-Fi / gateway
  |
 Yes
  v
Can reach destination network?
  | No
  +----> Check routing / firewall
  |
 Yes
  v
Can reach required transport port?
  | No
  +----> Check service / port / firewall
  |
 Yes
  v
Does application / TLS work?
  | No
  +----> Check certificate / auth / app logs
  |
 Yes
  v
SERVICE WORKING
```

A failed test does not always prove that a particular layer is broken.
Firewalls, routing policy, and server configuration can intentionally
block diagnostic traffic.

------------------------------------------------------------------------

# 20. Practical commands and Wireshark filters

## Windows commands

``` powershell
# IP configuration
ipconfig /all

# MAC address
getmac

# Test connectivity to gateway
ping 192.168.1.1

# Trace route
tracert example.com

# DNS lookup
nslookup example.com

# Test TCP port 443
Test-NetConnection example.com -Port 443

# Active connections and listening ports
netstat -ano

# Network adapters
Get-NetAdapter
```

## Linux commands

``` bash
# Show interfaces and IP addresses
ip addr

# Show routes
ip route

# Show neighbor table
ip neigh

# Test reachability
ping -c 4 192.168.1.1

# Trace route (tool availability varies)
traceroute example.com

# DNS lookup
dig example.com

# Listening TCP/UDP sockets
ss -tuln

# Capture packets (permissions may be required)
sudo tcpdump -i any
```

## Wireshark display filters

``` text
# All TCP packets
tcp

# All UDP packets
udp

# DNS packets
dns

# ICMP
icmp

# IPv6 ICMP
icmpv6

# Packets to/from a host
ip.addr == 192.0.2.10

# TCP port 443
tcp.port == 443

# TCP SYN packets
tcp.flags.syn == 1

# TCP reset packets
tcp.flags.reset == 1

# ARP
arp
```

### Practical lab

1.  Open Wireshark and select your active interface.
2.  Start capture.
3.  Open a website.
4.  Apply `dns` and inspect the query and response.
5.  Apply `tcp` and locate the SYN, SYN-ACK, and ACK handshake.
6.  Expand Ethernet, IP, TCP, TLS, and HTTP sections where visible.
7.  Run a ping and inspect ICMP packets.
8.  Run the Python TCP and UDP examples from your TCP/UDP notes and
    capture their traffic.

------------------------------------------------------------------------

# 21. Interview questions and answers

**1. What is the OSI model?**\
A seven-layer reference model used to understand network communication.

**2. Name all seven OSI layers.**\
Application, Presentation, Session, Transport, Network, Data Link,
Physical.

**3. What is the TCP/IP model?**\
A practical Internet protocol architecture commonly represented with
Application, Transport, Internet, and Link layers.

**4. What is the main purpose of the Application layer?**\
It provides network services and message formats used by applications.

**5. What does the Presentation layer do?**\
It describes data representation, translation, compression, and
encryption functions in the OSI model.

**6. What does the Session layer do?**\
It describes dialog establishment, coordination, and termination between
applications.

**7. What is the Transport layer responsible for?**\
Process-to-process delivery using ports, with transport behavior such as
TCP reliability or UDP datagrams.

**8. What is the difference between TCP and UDP?**\
TCP provides a reliable ordered byte stream; UDP provides datagrams
without built-in reliability or ordering.

**9. What does the Network layer do?**\
It provides logical addressing and packet routing between networks.

**10. What is an IP address?**\
A network-layer address used to identify an interface or endpoint for IP
communication.

**11. What does the Data Link layer do?**\
It provides framing and local-link delivery, commonly using MAC
addresses.

**12. What is a MAC address?**\
A link-layer address, commonly 48 bits for Ethernet.

**13. What does the Physical layer do?**\
It transmits bits as electrical, optical, or radio signals.

**14. What is encapsulation?**\
Adding protocol control information as data moves down the stack.

**15. What is decapsulation?**\
Processing and removing protocol control information as data moves up
the receiving stack.

**16. What is the difference between a switch and a router?**\
A typical Layer 2 switch forwards frames using MAC addresses; a router
forwards IP packets between networks.

**17. What is a default gateway?**\
The next-hop router a host uses for destinations outside its directly
connected networks.

**18. What is ARP?**\
A protocol used in IPv4 local networks to resolve an IPv4 address to a
link-layer address.

**19. Does IPv6 use ARP?**\
No. IPv6 uses Neighbor Discovery Protocol (NDP), based on ICMPv6.

**20. What is DNS?**\
A distributed naming system; DNS protocols let clients look up records
such as domain-to-address mappings.

**21. At which layer does a port number operate?**\
Transport layer.

**22. At which layer does an IP address operate?**\
Network layer.

**23. At which layer does a MAC address operate?**\
Data Link layer.

**24. What is ICMP used for?**\
Network-layer control and diagnostic messages, including ping Echo
Request/Reply.

**25. Does HTTPS operate directly at the Physical layer?**\
No. HTTPS is an application protocol protected by TLS and carried by an
underlying transport such as TCP or QUIC.

**26. Is TLS exactly OSI Layer 6?**\
No. It can be discussed alongside Presentation-layer security functions
conceptually, but real Internet protocol stacks do not map TLS neatly to
one OSI layer.

**27. What is a VLAN?**\
A logical Layer 2 network separation that creates distinct broadcast
domains.

**28. What is a router's routing table?**\
A set of routes used to select the next hop or outgoing interface for
destination IP prefixes.

**29. What is the difference between bandwidth and latency?**\
Bandwidth is data-carrying capacity; latency is delay.

**30. What is the difference between a packet and a frame?**\
A packet is commonly the Layer 3 unit; a frame is the Layer 2 unit
carrying it over a local link.

------------------------------------------------------------------------

# 22. Quick revision

## OSI model memory table

    Layer Name           Remember
  ------- -------------- -----------------------------
        7 Application    Services and requests
        6 Presentation   Format and representation
        5 Session        Dialog/session coordination
        4 Transport      Ports, TCP, UDP
        3 Network        IP and routing
        2 Data Link      Frames and MAC
        1 Physical       Bits and signals

## Data unit memory table

``` text
Application / Presentation / Session -> Data
Transport                            -> Segment (TCP) / Datagram (UDP)
Network                              -> Packet
Data Link                            -> Frame
Physical                             -> Bits
```

## Address memory table

``` text
Application -> Domain / URL / resource
Transport   -> Port
Network     -> IP address
Data Link   -> MAC address
Physical    -> Signal
```

## Device memory table

``` text
Hub / Repeater  -> Layer 1
Switch          -> Layer 2
Router          -> Layer 3
Firewall        -> Depends on inspection/function
Load balancer   -> Layer 4 or Layer 7, commonly
```

## Five key facts

1.  OSI has seven layers; TCP/IP is commonly shown with four.
2.  TCP and UDP are transport-layer protocols.
3.  IP addresses are Layer 3; ports are Layer 4; MAC addresses are Layer
    2.
4.  Encapsulation moves down the sender stack; decapsulation moves up
    the receiver stack.
5.  The OSI model is a conceptual troubleshooting and learning tool;
    real protocol stacks do not always fit it perfectly.

## Practice checklist

-   [ ] Draw the seven OSI layers without looking.
-   [ ] Explain the purpose of each layer in your own words.
-   [ ] Give two real-world examples for every layer.
-   [ ] Explain the TCP/IP four-layer model.
-   [ ] Compare OSI and TCP/IP.
-   [ ] Draw encapsulation and decapsulation.
-   [ ] Explain MAC vs IP vs port.
-   [ ] Explain switch vs router.
-   [ ] Run `ipconfig`, `ping`, `tracert`, `nslookup`, and `netstat`.
-   [ ] Capture DNS, TCP, UDP, ICMP, and ARP in Wireshark.
-   [ ] Troubleshoot a sample issue from Layer 1 upward.

------------------------------------------------------------------------

# 23. References

Use official standards and vendor-neutral documentation as primary
references.

1.  **ISO/IEC 7498-1 --- OSI Basic Reference Model**\
    https://www.iso.org/standard/20269.html

2.  **RFC 1122 --- Requirements for Internet Hosts: Communication
    Layers**\
    https://www.rfc-editor.org/rfc/rfc1122

3.  **RFC 791 --- Internet Protocol (IPv4)**\
    https://www.rfc-editor.org/rfc/rfc791

4.  **RFC 8200 --- Internet Protocol, Version 6 (IPv6) Specification**\
    https://www.rfc-editor.org/rfc/rfc8200

5.  **RFC 9293 --- Transmission Control Protocol (TCP)**\
    https://www.rfc-editor.org/rfc/rfc9293

6.  **RFC 768 --- User Datagram Protocol (UDP)**\
    https://www.rfc-editor.org/rfc/rfc768

7.  **RFC 826 --- Address Resolution Protocol (ARP)**\
    https://www.rfc-editor.org/rfc/rfc826

8.  **RFC 4861 --- IPv6 Neighbor Discovery**\
    https://www.rfc-editor.org/rfc/rfc4861

9.  **RFC 8446 --- TLS 1.3**\
    https://www.rfc-editor.org/rfc/rfc8446

10. **RFC 9110 --- HTTP Semantics**\
    https://www.rfc-editor.org/rfc/rfc9110

11. **RFC 9114 --- HTTP/3**\
    https://www.rfc-editor.org/rfc/rfc9114

12. **IANA Service Name and Transport Protocol Port Number Registry**\
    https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml

13. **Wireshark User's Guide**\
    https://www.wireshark.org/docs/wsug_html_chunked/

14. **Microsoft --- Windows networking commands**\
    https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands

15. **Cisco Networking Basics**\
    https://www.cisco.com/

------------------------------------------------------------------------

## Suggested repository structure

``` text
Networking-/
|
+-- README.md
|
+-- 01-Networking-Fundamentals/
|   +-- 01-OSI-Model-Complete-Notes.md
|   +-- 02-TCP-IP-Model.md
|   +-- 03-Encapsulation-and-Decapsulation.md
|   +-- 04-Network-Devices-and-Addressing.md
|
+-- 02-Transport-Layer/
|   +-- 01-TCP-Complete-Notes.md
|   +-- 02-UDP-Complete-Notes.md
|   +-- 03-TCP-vs-UDP-Comparison.md
|   +-- Examples/
|
+-- 03-Network-Layer/
+-- 04-Data-Link-Layer/
+-- 05-Physical-Layer/
+-- 06-Network-Security/
+-- 07-Practical-Labs/
+-- References/
```

**Suggested commit:**

``` bash
git add .
git commit -m "Add complete OSI and TCP-IP networking layer notes"
git push origin main
```

> **Study advice:** For each layer, learn its responsibility, data unit,
> addressing method, important protocols, devices, one real-world
> example, and one troubleshooting command. Then practise explaining how
> a browser request travels from your laptop to a web server.
