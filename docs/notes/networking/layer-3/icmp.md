# Internet Control Message Protocol (ICMP)

Encapsulated in IP packets. Their respective goal varies depending on the protocol.

## ICMP (v4)

Protocol used to diagnose connectivity between hosts. Used with IPv4.

### Header

ICMP packets are always encapsulated in IPv4 packets, thus address resolution is done outside of the following header :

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
            <td></td>
            <td colspan="32">... IPv4 header</td>
        </tr>
        <tr>
            <td>0</td>
            <td colspan="8">Message Type</td>
            <td colspan="8">Code</td>
            <td colspan="16">Checksum</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="32">Rest Of Header (Additional Fields or <code>0x00000000</code>)</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="32">Data</td>
        </tr>
    </table>
</div>

| Field             | Length   | Description                                  | Value                                                                                                                                                                                                                                                                                       |
| ----------------- | -------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Message Type      | 1B       | Identifies the ICMP message type.            | `0` : Echo Reply<br>`3` : Destination Unreachable<br>`5` : Redirect<br>`8` : Echo Request<br>`11` : Time Exceeded<br>`12` : Parameter Problem<br>`13` : Timestamp Request<br>`14` : Timestamp Reply                                                                                         |
| Code              | 1B       | Precises the reason why this packet is sent. | Type `0`, `8`, `9`, `10`, `13`, `14` : `0`<br><br>Type `3` :<br>`0` : Network unreachable<br>`1` : Host unreachable<br>`2` : Protocol unreachable<br>`3` : Port unreachable<br>`4` : Fragmentation needed<br>`6` : Destination network unknown<br>`7` : Destination host unknown<br><br>... |
| Checksum          | 2B       | Checksum.                                    | Checksum                                                                                                                                                                                                                                                                                    |
| Additional Fields | 4B       | Field split amongst different subfields.     | - `Identifier (2B) + Sequence (2B)` for pings.<br>- `0x00000000` for errors.<br>- `Pointer (1B) + 0x000000` for param problem.<br>- `Gateway` for redirects.                                                                                                                                |
| Data              | Variable |                                              | Can be filled accordingly                                                                                                                                                                                                                                                                   |

## ICMPv6

TODO
Used with IPv6.

### Header

ICMPv6 packets are always encapsulated in IPv6 packets, thus address resolution is done outside of the following header :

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
            <td></td>
            <td colspan="32">... IPv6 header</td>
        </tr>
        <tr>
            <td>0</td>
            <td colspan="8">Message Type</td>
            <td colspan="8">Code</td>
            <td colspan="16">Checksum</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="32">Rest Of Header (Additional Fields or <code>0x00000000</code>)</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="32">Data</td>
        </tr>
    </table>
</div>

| Field             | Length   | Description                                  | Value                                                                                                                                                                                                                                                                                       |
| ----------------- | -------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Message Type      | 1B       | Identifies the ICMP message type.            | `0` : Echo Reply<br>`3` : Destination Unreachable<br>`5` : Redirect<br>`8` : Echo Request<br>`11` : Time Exceeded<br>`12` : Parameter Problem<br>`13` : Timestamp Request<br>`14` : Timestamp Reply                                                                                         |
| Code              | 1B       | Precises the reason why this packet is sent. | Type `0`, `8`, `9`, `10`, `13`, `14` : `0`<br><br>Type `3` :<br>`0` : Network unreachable<br>`1` : Host unreachable<br>`2` : Protocol unreachable<br>`3` : Port unreachable<br>`4` : Fragmentation needed<br>`6` : Destination network unknown<br>`7` : Destination host unknown<br><br>... |
| Checksum          | 2B       | Checksum.                                    | Checksum                                                                                                                                                                                                                                                                                    |
| Additional Fields | 4B       | Field split amongst different subfields.     | - `Identifier (2B) + Sequence (2B)` for pings.<br>- `0x00000000` for errors.<br>- `Pointer (1B) + 0x000000` for param problem.<br>- `Gateway` for redirects.                                                                                                                                |
| Data              | Variable |                                              | Can be filled accordingly                                                                                                                                                                                                                                                                   |

### Patterns

TODO