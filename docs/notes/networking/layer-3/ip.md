# Internet Protocol (IP)

Protocol organized in addresses to communicate between nodes of different networks.
Two distinct IP versions exist : `IPv4` and `IPv6`.

## Communication modes

| Mode      | Definition               | Description                                                                                                 | Example                                                           |
| --------- | ------------------------ | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Unicast   | 1:1 communication.       | Direct communication between an emitter and a single receiver.                                              | Connecting to a website.                                          |
| Broadcast | 1:All communication.     | A single emitter sends a packet to its entire LAN. Is not routed. Does no longer exist in IPv6.             | -DHCP discover request.<br>-Host ID full of 1's.                  |
| Multicast | 1:Many communication.    | A single emitter can send communications to a dedicated group of machines. Works like a subscription model. | -mDNS (IPv4 support through Class D addresses).<br>-IPv6-native.  |
| Anycast   | 1:Nearest communication. | A myriad of geographically separate servers share the same IP address. Routing determines the nearest host. | Root DNS servers being interconnected but geographically distant. |

## Range types

| Scope                  | Definition                                      |
| ---------------------- | ----------------------------------------------- |
| Loopback               | Local-to-host traffic. Cannot be routed out.    |
| Link local             | Local-to-subnet traffic. Cannot be routed out.  |
| Private / Local unique | Internal network traffic. Cannot be put online. |
| Global unicast         | Can reach internet and navigate everywhere.     |

## IPv4

The first IP protocol that was used worldwide.

### Classes

| Class | Prefix     | Net ID Range                     | Base Mask                    |
| ----- | ---------- | -------------------------------- | ---------------------------- |
| A     | `0xxxxxxx` | `1.0.0.0` to `126.0.0.0`         | `255.0.0.0`, noted `/8`      |
| B     | `10xxxxxx` | `128.0.0.0` to `191.255.0.0`     | `255.255.0.0`, noted `/16`   |
| C     | `110xxxxx` | `192.0.0.0` to `223.255.255.0`   | `255.255.255.0`, noted `/24` |
| D     | `1110xxxx` | `224.0.0.0` to `239.255.255.255` | /, considered `/4`           |
| E     | `1111xxxx` | `240.0.0.0` to `255.255.255.255` | /, considered `/4`           |

??? warning "Reserved addresses"
	- `0.0.0.0/8` : the default/unspecified address.
	- `127.0.0.0/8` : the loopback address (`127.0.0.1` = `localhost`).
	- `255.255.255.255`: broadcast in the entire network, and is useful in DHCP discover requests, as the machine does not know anything about the network it is in yet.
	- `169.254.0.0/16`: link local, doesn't get routed at all to keep packets in the network.

??? note "Behaviors"
	- `Address & Mask = Net ID`. All 1's give the Net ID.
	- `Address & !Mask = Host ID`.
	- If the Host ID is full of 0's, the address is a network address.
	- If the Host ID is full of 1's, the address is a broadcast address.
	- Subnetting consists in toggling additional 0's into 1's from left to right on the mask to create subnets.

### Header

!!! warning "Padding"
	The header must be aligned on 4B. That's why depending on the IP options, an extra padding may be inserted.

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
            <td colspan="4">Version</td>
            <td colspan="4">IHL</td>
            <td colspan="8">Type of Service</td>
            <td colspan="16">Total Length</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="16">Identification</td>
            <td>R</td>
            <td>DF</td>
            <td>MF</td>
            <td colspan="13">Fragment Offset</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="8">TTL</td>
            <td colspan="8">Protocol</td>
            <td colspan="16">Checksum</td>
        </tr>
        <tr>
            <td>12</td>
            <td colspan="32">Source Address</td>
        </tr>
        <tr>
            <td>16</td>
            <td colspan="32">Destination Address</td>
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

| Field                        | Length   | Description                                                                                                           | Value                                                          |
| ---------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Version                      | 4b       | Protocol version. Version 4.                                                                                          | `0100`                                                         |
| I(nternet) H(eader) L(ength) | 4b       | Header length. The value is multiplied by 4 to align it on 4B.                                                        | `5-15 * 4 = 20-60`                                             |
| Type of Service              | 1B       | Defines handling priority. Now divided in two distinct parts : `DSCP` (6b) and `ECN` (2b).                            | `0x00` to `0xFF`                                               |
| Total Length                 | 2B       | Total length in bytes. Defines the maximum IP packet size of `2^16` bytes.                                            | `(IHL * 4) + \|Data\|`<br>in `20-65535`                        |
| Identification               | 2B       | Unique identifier given to the initial packet. Helps the recipient in regrouping split packets back.                  | `0-65535`                                                      |
| R(eserved)                   | 1b       | /                                                                                                                     | `0`                                                            |
| D(on't) F(ragment)           | 1b       | If enabled, disables fragmentation.                                                                                   | `0`: Allows fragmentation.<br>`1`: Disallow fragmentation.     |
| M(ore) F(ragments)           | 1b       | If set to 1, indicates that further fragments are incoming (to assemble them back).                                   | `0`: No remaining fragment.<br>`1`: More fragments are coming. |
| Fragment Offset              | 13b      | Indicates the exact position in bytes relative to the original packet. Multiplied by 8 to express an amount of bytes. | `0-8191 * 8 = 0-65528`                                         |
| T(ime) T(o) L(ive)           | 1B       | Number of hops before the packet gets discarded. Gets decreased by each network node until it reaches 0.              | `0-255`                                                        |
| Protocol                     | 1B       | IANA ID for the protocol encapsulated by this packet.                                                                 | `0-255`<br>-`1`: ICMP<br>-`6`: TCP<br>-`17`: UDP<br>...        |
| Checksum                     | 2B       | Checksum. Recalculated at every hop as the TTL dicreases.                                                             | Checksum                                                       |
| Source Address               | 4B       | Source address.                                                                                                       | IP                                                             |
| Destination Address          | 4B       | Destination address.                                                                                                  | IP                                                             |
| Options + Padding            | 0-40B    | Additional options. Padding is here to ensure the word is aligned on a multiple of 4B.                                | /                                                              |
| Data                         | 0-65515B | The data segment of the packet.                                                                                       | /                                                              |

### Attack types

- **IP spoofing** : Faking the source IP address to impersonate a trusted host, bypass IP rules, or launch reflection attacks (tricking third-party servers into replying to the victim).
- **Fragmentation attacks** : Abusing IP packet splitting to slip past firewalls or **IDS** (Intrusion Detection Systems, which monitor traffic for attacks) or crash a target.
  - **Overfragmentation (tiny fragments)** : Splitting packets into abnormally small pieces to hide headers/payloads from inspection.
  - **Fragment overlap** : Tweaking the **Fragment Offset** (the field telling the receiver where each piece fits) so fragments overwrite each other and confuse the OS during reassembly (e.g., **Teardrop**).
- **Source routing abuse** : Using IP options (**Loose/Strict Source Routing**) to force packets through an attacker-controlled path.
- **TTL manipulation** : Setting a low **TTL / Hop Limit** (router counter that stops packets from looping forever) so packets expire before reaching an IDS, or to map the network (e.g., traceroute recon).

### Resilience

IPv4 cannot verify who actually sent a packet (source IPs are easy to fake). Protections rely on filtering and extra layers:

- **BCP 38 / uRPF (Unicast Reverse Path Forwarding)** : Router check that drops packets arriving on an interface that doesn't match their source IP.
- **Fragmentation filtering** : Firewalls reassemble or drop abnormal/overlapping fragments before they reach the target.
- **ICMP rate limiting** : Limits or blocks unnecessary **ICMP** messages (diagnostic/error traffic like `ping` or Redirects) to stop floods and scans.
- **IPsec** : Protocol suite that adds real L3 encryption and authentication when enabled (commonly used in VPNs).

## IPv6

TODO

### Header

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
            <td colspan="4">Version</td>
            <td colspan="8">Traffic Class</td>
            <td colspan="20">Flow Label</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="16">Payload Length</td>
            <td colspan="8">Next Header</td>
            <td colspan="8">Hop Limit</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="32" rowspan="4">Source Address</td>
        </tr>
        <tr><td>12</td></tr>
        <tr><td>16</td></tr>
        <tr><td>20</td></tr>
        <tr>
            <td>24</td>
            <td colspan="32" rowspan="4">Destination Address</td>
        </tr>
        <tr><td>28</td></tr>
        <tr><td>32</td></tr>
        <tr><td>36</td></tr>
        <tr>
            <td>40</td>
            <td colspan="32">Data</td>
        </tr>
    </table>
</div>

| Field               | Length  | Description                                                                                            | Value                                                      |
| ------------------- | ------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| Version             | 4b      | Protocol version. Version 6.                                                                           | `0110`                                                     |
| Traffic Class       | 1B      | Priority and congestion control (equivalent to IPv4's ToS field). Contains `DSCP` (6b) and `ECN` (2b). | `0x00` to `0xFF`                                           |
| Flow Label          | 20b     | Tags packets receive from a source host so that routers can keep sending them via the same path.       | Set by source host                                         |
| Payload Length      | 2B      | Data segment length in bytes. Defines the maximum IP packet size of `2^16` bytes.                      | `\|Data\|`<br>in `0-65535`                                 |
| Next Header         | 1B      | IANA ID for the protocol encapsulated by this packet.                                                  | `0-255`<br>-`6`: TCP<br>-`17`: UDP<br>-`58`: ICMPv6<br>... |
| Hop Limit           | 1B      | Same as IPv4's TTL. Maximum amount of hops before the packet is discarded.                             | `0-255`                                                    |
| Source Address      | 16B     | Source address.                                                                                        | IP                                                         |
| Destination Address | 16B     | Destination address.                                                                                   | IP                                                         |
| Data                | Varying | The data segment of the packet.                                                                        | /                                                          |
