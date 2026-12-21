# Transmission Control Protocol (TCP)

TCP is a connection-based protocol considered safe as it ensures packets are received, in the proper order.
## Header

<div class="packet-frame-wrapper">
    <table class="packet-frame">
        <colgroup>
            <col style="width: 40px;"/>
            <col span="32" style="width: 3%;"/>
        </colgroup>
        <tr>
            <td></td>
            <td colspan="8">0 - 7</td>
            <td colspan="8">8 - 15</td>
            <td colspan="8">16 - 23</td>
            <td colspan="8">24 - 31</td>
        </tr>
        <tr>
            <td>0</td>
            <td colspan="16">Source Port</td>
            <td colspan="16">Destination Port</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="32">Sequence Number</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="32">Acknowledgment Number</td>
        </tr>
        <tr>
            <td>12</td>
            <td colspan="4">Header Size</td>
            <td colspan="4">Reserved</td>
            <td class="v-text">CWR</td>
            <td class="v-text">ECE</td>
            <td class="v-text">URG</td>
            <td class="v-text">ACK</td>
            <td class="v-text">PSH</td>
            <td class="v-text">RST</td>
            <td class="v-text">SYN</td>
            <td class="v-text">FIN</td>
            <td colspan="16">Window</td>
        </tr>
        <tr>
            <td>16</td>
            <td colspan="16">Checksum</td>
            <td colspan="16">Urgent Pointer</td>
        </tr>
        <tr>
            <td>20</td>
            <td colspan="24">Options (0-40 bytes)</td>
            <td colspan="8">Padding (4B alignment)</td>
        </tr>
        <tr>
            <td>20</td>
            <td colspan="32">Data</td>
        </tr>
    </table>
</div>

| Field                 | Length   | Description                                                                                            | Value                     |
| --------------------- | -------- | ------------------------------------------------------------------------------------------------------ | ------------------------- |
| Source Port           | 2B       | Source port from which the packet was sent.                                                            | `0-65535`                 |
| Destination Port      | 2B       | Destination port, where the packet needs to go.                                                        | `0-65535`                 |
| Sequence Number       | 4B       | Byte counter of the first payload byte. Gets incremented over time by the length (see examples below). | `0-4294967295`            |
| Acknowledgment Number | 4B       | Next sequence number expected from the peer (valid when `ACK=1`).                                      | `0-4294967295`            |
| Header Size           | 4b       | TCP header size. Expressed in 4B words.                                                                | `5-15` (20B min, 60B max) |
| Reserved              | 4b       | /                                                                                                      | `0000`                    |
| CWR                   | 1b       | Congestion Window Reduced (ECN congestion response).                                                   | `0`/`1`                   |
| ECE                   | 1b       | ECN-Echo (indicates network congestion or ECN capability).                                             | `0`/`1`                   |
| URG                   | 1b       | Marks the `Urgent Pointer` field as significant.                                                       | `0`/`1`                   |
| ACK                   | 1b       | Marks the `Acknowledgment Number` field as significant.                                                | `0`/`1`                   |
| PSH                   | 1b       | Requests immediate delivery of buffered data to the application.                                       | `0`/`1`                   |
| RST                   | 1b       | Immediately aborts/resets the connection.                                                              | `0`/`1`                   |
| SYN                   | 1b       | Synchronizes sequence numbers to initiate a connection.                                                | `0`/`1`                   |
| FIN                   | 1b       | Gracefully closes the sender's transmission stream.                                                    | `0`/`1`                   |
| Window                | 2B       | Available receive buffer size advertised for flow control.                                             | `0-65535`                 |
| Checksum              | 2B       | Integrity check covering TCP header, data, and IP pseudo-header.                                       | Checksum                  |
| Urgent Pointer        | 2B       | Byte offset from `Seq` pointing to the end of urgent data (`URG=1`).                                   | `0` (unless `URG`=`1`)    |
| Options               | 0-40B    | Optional extensions (MSS, Window Scale, SACK, Timestamps).                                             | /                         |
| Padding               | 0-3B     | Zero bits added so the header ends on a 32-bit (4B) boundary.                                          | `0x00`                    |
| Data                  | Variable | The data segment of the packet.                                                                        | /                         |

## Patterns

The protocol features a few normalized patterns used to communicate. Packets sent will reflect the state using the different bits available.

### Initiating a connection

3-way handshake :

```plaintext
Client                                                     Server
   |                                                          |  
   +----- [SYN], Seq=0 -------------------------------------->|  
   |                                                          |  
   |<---- [SYN, ACK], Seq=0, Ack=1 ---------------------------+  
   |                                                          |  
   +----- [ACK], Seq=1, Ack=1 ------------------------------->|  
   |                                                          |  
   |===== Connection established =============================|  
   |                                                          |  
```

### Sending data

- `[ACK]` as a sender : Put data in the tcp buffer.
- `[PSH, ACK]` as a sender : Put data in the tcp buffer and delivers it to the app (releases it from the buffer).

```plaintext
Client                                                     Server
   |                                                          |  
   |===== Request ============================================|  
   |                                                          |  
   +----- [ACK], Seq=1, Ack=1, Len=w ------------------------>|  
   |                                                          |  
   +----- [PSH, ACK], Seq=w+1, Ack=1, Len=x ----------------->|  
   |                                                          |  
   |<---- [ACK], Seq=1, Ack=w+x+1 ----------------------------+  
   |                                                          |  
   |===== Response ===========================================|  
   |                                                          |  
   |<---- [ACK], Seq=1, Ack=w+x+1, Len=y ---------------------+  
   |                                                          |  
   |<---- [PSH, ACK], Seq=y+1, Ack=w+x+1, Len=z --------------+  
   |                                                          |  
   +----- [ACK], Seq=w+x+1, Ack=y+z+1 ----------------------->|  
   |                                                          |  
```

### Terminating a connection

4-way handshake :

```plaintext
Client                                                     Server
   |                                                          |  
   +----- [FIN, ACK], Seq=a, Ack=b -------------------------->|  
   |                                                          |  
   |<---- [ACK], Seq=b, Ack=a+1 ------------------------------+  
   |                                                          |  
   |===== Half closed ========================================|  
   |                                                          |  
   |<---- [FIN, ACK], Seq=b, Ack=a+1 -------------------------+  
   |                                                          |  
   +----- [ACK], Seq=a+1, Ack=b+1 --------------------------->|  
   |                                                          |  
   |===== Fully closed =======================================|  
   |                                                          |  
```

### Unavailable port

The client tries to initiate a connection, but the port is not open.

```plaintext
Client                                                     Server
   |                                                          |  
   +----- [SYN], Seq=0 -------------------------------------->|  
   |                                                          |  
   |<---- [RST, ACK], Seq=0, Ack=1 ---------------------------+  
   |                                                          |  
   |===== No connection ======================================|  
   |                                                          |  
```

### Brutal interruption

The connection got closed abruptly. Symmetrical depending on who closed the connection.

```plaintext
Client                                                     Server
   |                                                          |  
   |<---- [RST, ACK], Seq=a, Ack=b ---------------------------+  
   |                                                          |  
   |===== Fully closed =======================================|  
   |                                                          |  
```

## Attack types

- **SYN flooding (DoS)** : Spamming **SYN** packets (the flag starting a TCP handshake), often with fake IPs, without finishing the **3-way handshake** — filling up the server's **backlog** (queue of half-open connections).
- **TCP RST injection** : Sending a fake **RST** packet (reset flag that kills a connection) matching the session's **4-tuple** (source/destination IP and port) and sequence number to drop an active connection.
- **TCP session hijacking** : Sniffing or guessing **sequence/ack numbers** (byte counters tracking data order) to inject fake data into an open TCP connection.
- **Stealth / flag scanning** : Sending abnormal flag combinations (**SYN**, **FIN**, **NULL**, **Xmas**) to find open ports and infer firewall rules.
- **Slowloris (application-assisted)** : Keeping many TCP connections open by sending partial HTTP headers very slowly, draining the server's connection pool (max simultaneous connections).

## Resilience

TCP handles lost packets well, but its handshake can be abused to exhaust memory or hijack a session:

- **SYN cookies** : The server packs connection info into the `SYN-ACK` sequence number instead of allocating memory until the 3-way handshake finishes (stops SYN floods).
- **Random ISN (Initial Sequence Number)** : Using unpredictable starting sequence numbers makes hijacking or blind RST injection nearly impossible.
- **TCP-AO (RFC 5925)** : Cryptographically signs TCP segments to prove who sent them (mostly used for **BGP** internet routing).
- **Reverse proxies / rate limiting** : Intermediate servers that absorb floods and drop malformed packets before they hit the application.