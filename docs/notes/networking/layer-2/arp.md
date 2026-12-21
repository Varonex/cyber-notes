# Address Resolution Protocol (ARP)

ARP is used to map `MAC` and `IPv4` addresses altogether via broadcasts and answers. Switches can save DHCP results to verify the validity of an ARP request, by building an internal table.

!!! danger "Implicit Trust"
	Because ARP is stateless and built on implicit trust, spoofing is trivial unless protections like **DHCP Snooping** and **Dynamic ARP Inspection (DAI)** are enabled on the switches. This also makes ARP fragile to tamper with, as a single forged reply can easily break local connectivity or redirect traffic across the LAN.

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
            <td colspan="16">HTYPE</td>
            <td colspan="16">PTYPE</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="8">HLEN</td>
            <td colspan="8">PLEN</td>
            <td colspan="16">OPER</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="32">Sender Hardware Address</td>
        </tr>
        <tr>
            <td>12</td>
            <td colspan="16" class="open-top"></td>
            <td colspan="16">Sender Protocol Address</td>
        </tr>
        <tr>
            <td>16</td>
            <td colspan="16">Sender Protocol Address (cont.)</td>
            <td colspan="16" class="open-bottom"></td>
        </tr>
        <tr>
            <td>20</td>
            <td colspan="32">Target Hardware Address</td>
        </tr>
        <tr>
            <td>24</td>
            <td colspan="32">Target Protocol Address</td>
        </tr>
    </table>
</div>

| Field                          | Length   | Description                                  | Value                                                                                                                                                                                        |
| ------------------------------ | -------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HTYPE (Hardware Type)          | 2B       | Data link layer technology type.             | `0x0001` : Ethernet                                                                                                                                                                          |
| PTYPE (Protocol Type)          | 2B       | Network layer protocol type being resolved.  | `0x0800` : IPv4                                                                                                                                                                              |
| HLEN (Hardware Address Length) | 1B       | Length of hardware addresses in bytes.       | `6` for MAC addresses                                                                                                                                                                        |
| PLEN (Protocol Address Length) | 1B       | Length of protocol addresses in bytes.       | `4` for IPv4                                                                                                                                                                                 |
| OPER (Operation)               | 2B       | Type of packet. Either a request or a reply. | `1` : ARP request<br>`2` : ARP reply<br><br>`3` : Reverse ARP request (obsolete)<br>`4` : Reverse ARP reply (obsolete)<br><br>`8` : InARP request (obsolete)<br>`9` : InARP reply (obsolete) |
| Sender Hardware Address        | `$HLEN`B | Sender Layer-2 address.                      | Sender MAC address                                                                                                                                                                           |
| Sender Protocol Address        | `$PLEN`B | Sender Layer-3 address.                      | Sender IPv4 address, or `0.0.0.0` in ARP probes to avoid polluting others' ARP tables                                                                                                        |
| Target Hardware Address        | `$HLEN`B | Target Layer-2 address.                      | `00:00:00:00:00:00`, or target MAC depending on the situation                                                                                                                                |
| Target Protocol Address        | `$PLEN`B | Target Layer-3 address.                      | Target IPv4 address                                                                                                                                                                          |

## Patterns

### ARP Request/Reply

Machine A broadcasts to everyone, and a single machine answers :

```plaintext
C      A                                                          B
|      |                                                          |
|<-----+----- [Req], OPER=1 --------+---------------------------->|
|      |      SHA=MAC_A             | SPA=IP_A                    |
|      |      THA=00:00:00:00:00:00 | TPA=IP_B                    |
|      |                                                          |
|      |<---- [Rep], OPER=2 --------------------------------------+
|      |      SHA=MAC_B | SPA=IP_B                                |
|      |      THA=MAC_A | TPA=IP_A                                |
|      |                                                          |
|      |===== MAC Address referenced =============================|
|      |                                                          |
```

### ARP Probe

Check if an IP address is taken. `SPA` is `0.0.0.0` to avoid filling the cache of other devices :

```plaintext
C      A                                                          B
|      |                                                          |
|<-----+----- [Req], OPER=1 --------+---------------------------->|
|      |      SHA=MAC_A             | SPA=0.0.0.0                 |
|      |      THA=00:00:00:00:00:00 | TPA=IP_X                    |
|      |                                                          |
|      |===== IP Address X available (if no answer) ==============|
|      |                                                          |
|      |<---- [Rep], OPER=2 --------------------------------------+
|      |      SHA=MAC_B | SPA=IP_X                                |
|      |      THA=MAC_A | TPA=0.0.0.0                             |
|      |                                                          |
|      |===== IP Address X unavailable ===========================|
|      |                                                          |
```

### Gratuitous ARP

A device reminds everyone else their MAC/IP correlation :

```plaintext
C      A                                                          B
|      |                                                          |
|<-----+----- [Req/Rep], OPER=1 or 2 ---------------------------->|
|      |      SHA=MAC_A             | SPA=IP_A                    |
|      |      THA=00:00:00:00:00:00 | TPA=IP_A (SPA == TPA)       |
|      |      (or ff:ff:ff:ff:ff:ff)                              |
|      |                                                          |
```

!!! tip "ARP Poisoning"
	As ARP is based on implicit trust, GARP can be used to easily spoof anyone !

## Attack types

- **ARP spoofing (ARP poisoning)** : Sending fake ARP replies to link the attacker's MAC address to someone else's IP (usually the gateway). **Gratuitous ARP** (an unsolicited broadcast announcing an IP-to-MAC mapping) can do this to any host without waiting for a request.
  - **Man-in-the-Middle (MitM)** : Poisoning both the victim and the gateway so all traffic secretly passes through the attacker.
  - **Denial of Service (DoS)** : Linking a target's IP to a fake/dead MAC address so its traffic gets dropped.
- **ARP flooding / cache exhaustion** : Spamming fake ARP requests/replies to fill up a host's or switch's ARP cache (the temporary IP-to-MAC table) and slow down the network.

## Resilience

ARP has no built-in security (no auth, no memory). Protections must come from the switch:

- **Dynamic ARP Inspection (DAI) + DHCP Snooping** : The switch builds a trusted `IP / MAC / Port` table from valid DHCP leases (DHCP Snooping) and drops any ARP packet that doesn't match it (DAI).
- **Static ARP entries** : Manually locking important IPs (like the gateway) to a MAC address. Only practical on small networks.
- **Port Security** : Limits how many MAC addresses a switch port can accept, blocking ARP flooding.
- **VLANs (Virtual LANs)** : Splits the network into smaller isolated groups so spoofing affects fewer devices.