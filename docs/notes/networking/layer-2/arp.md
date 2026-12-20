# Address Resolution Protocol (ARP)

ARP is used to map `MAC` and `IPv4` addresses altogether via broadcasts and answers. Switches can save DHCP results to verify the validity of an ARP request, by building an internal table.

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

TODO

## Attack types

- **ARP spoofing (ARP poisoning)** : sending forged ARP replies to associate the attacker's MAC address with another host's IP (typically the gateway).
  - **Man-in-the-Middle (MitM)** : poisoning both the victim and the gateway so all traffic passes through the attacker.
  - **Denial of Service (DoS)** : associating a target's IP with a non-existent or unrouted MAC address (blackholing traffic).
- **ARP flooding / cache exhaustion** : sending large volumes of unsolicited ARP requests/replies to overwhelm a host's or switch's ARP cache and degrade performance.