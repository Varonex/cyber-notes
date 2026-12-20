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

- **UDP flooding (DoS)** : sending a high volume of UDP packets to random or targeted ports, forcing the host to consume resources processing them and replying with `ICMP Port Unreachable` messages.
- **Amplification / reflection attacks** : spoofing the victim's source IP and sending small queries to open UDP servers (e.g., DNS, NTP, Memcached, SSDP) so they flood the victim with much larger responses.
- **UDP spoofing / packet injection** : since UDP is connectionless and stateless, trivially forging the source IP/port to inject arbitrary datagrams into trusting services.