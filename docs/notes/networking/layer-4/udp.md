# User Datagram Protocol (UDP)

UDP is a connectionless protocol used to quickly send data, with no inbuilt security features when it comes to packet ordering and packet loss.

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
            <td colspan="16">Datagram Length</td>
            <td colspan="16">Checksum</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="32">Data</td>
        </tr>
    </table>
</div>

| Field            | Length   | Description                                                 | Value     |
| ---------------- | -------- | ----------------------------------------------------------- | --------- |
| Source Port      | 2B       | Source port from which the packet was sent.                 | `0-65535` |
| Destination Port | 2B       | Destination port, where the packet needs to go.             | `0-65535` |
| Datagram Length  | 2B       | Length of the entire datagram (header + data).              | `8-65535` |
| Checksum         | 2B       | Integrity checksum. Optional in IPv4 but mandatory in IPv6. | Checksum  |
| Data             | Variable | The data segment of the datagram.                           | /         |

## Patterns

There are no handshakes whatsoever when it comes to UDP. Everything is fire-and-forget.

### Request/Reply

No handshake :

```plaintext
Client                                                     Server
   |                                                          |  
   |===== Request ============================================|  
   |                                                          |  
   +----- [UDP] Len=x --------------------------------------->|  
   |                                                          |  
   |===== Response ===========================================|  
   |                                                          |  
   |<---- [UDP] Len=y ----------------------------------------+  
   |                                                          |  
```

### Fire-and-Forget

No handshake :

```plaintext
Client                                                     Server
   |                                                          |  
   +----- [UDP] Len=x --------------------------------------->|  
   |                                                          |   
   +----- [UDP] Len=y --------------------------------------->|  
   |                                                          |  
   +----- [UDP] Len=z --------------------------------------->|  
   |                                                          |   
   |===== No response from server ============================|   
   |                                                          |   
```

### Port Unreachable

ICMP used :

```plaintext
Client                                                     Server
   |                                                          |  
   +----- [UDP] Len=x --------------------------------------->|  
   |                                                          |   
   |===== Unreachable ========================================|  
   |                                                          |  
   |<---- [ICMP] Destination Unreachable (3,3) ---------------+  
   |                                                          |  
```

### Open/Filtered

The port is either open (but no answers are expected), or the datagram was dropped (filtered by a firewall) :

```plaintext
Client                                                     Server
   |                                                          |  
   +----- [UDP] Len=x --------------------------------------->|  
   |                                                          |  
   |===== No response from server ============================|   
   |                                                          |   
```

## Attack types

- **UDP flooding (DoS)** : Blasting UDP packets at random or specific ports so the host wastes resources handling them and replying with **ICMP Port Unreachable** errors.
- **Amplification / reflection attacks** : Spoofing the victim's IP and sending tiny requests to open UDP services (**DNS**, **NTP**, **Memcached**, **SSDP**) so they flood the victim with much larger replies.
- **UDP spoofing / packet injection** : Since UDP has no handshake or state, it is easy to fake the source IP/port and inject arbitrary data into trusting services.

## Resilience

UDP has **no built-in security or reliability** at all. Protections must live at the network or application layer:

- **BCP 38 / uRPF** : Drops spoofed source IPs at the network edge to limit amplification attacks.
- **Rate limiting / RRL (Response Rate Limiting)** : Caps how fast exposed services like DNS or NTP can reply to similar queries.
- **Stateless challenges / cookies** : Protocols built on UDP — like **QUIC** (used by HTTP/3) and **DTLS** (TLS for UDP) — verify the client's IP is real before sending large replies.
- **Firewalls / ACLs (Access Control Lists)** : Allow/deny rules that only keep strictly required UDP ports open.