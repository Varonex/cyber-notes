# Ethernet (802.3)

Ethernet frame for cabled connections.

## Header

!!! note "VLAN Tag"
    The VLAN Tag is part of the 802.1Q norm about the VLAN specification. It may not be present if the computer is not linked to a VLAN, or if the frame did not get tagged as it did not need to go through any switch. See the VLAN specification.

!!! warning "Minimum size"
	An ethernet frame must be at least 64B long. That means it may use extra padding after the data segment to reach that minimum size.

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
            <td colspan="32">MAC Destination</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="16" class="open-top"></td>
            <td colspan="16" class="open-bottom">MAC Source</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="32"></td>
        </tr>
        <tr>
            <td>12</td>
            <td colspan="32">VLAN Tag (Optional)</td>
        </tr>
        <tr>
            <td>12</td>
            <td colspan="16">Ethernet Type</td>
            <td colspan="16">Data</td>
        </tr>
        <tr>
            <td>16</td>
            <td colspan="16" class="open-right"></td>
            <td colspan="8" class="open-top"></td>
            <td colspan="8">Padding (64B min size)</td>
        </tr>
        <tr>
            <td>20</td>
            <td colspan="32">FCS</td>
        </tr>
    </table>
</div>

| Field                      | Length   | Description                                                                                     | Value                                                                                                                                                                                                                                                                            |
| -------------------------- | -------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MAC Destination            | 6B       | MAC Destination address.                                                                        | MAC                                                                                                                                                                                                                                                                              |
| MAC Source                 | 6B       | MAC Source address.                                                                             | MAC                                                                                                                                                                                                                                                                              |
| VLAN Tag                   | 0/4B     | Optional VLAN tag when the frame traverses a tagged **Trunk** link. See the VLAN specification. | /                                                                                                                                                                                                                                                                                |
| Ethernet Type              | 2B       | Type of ethernet packet.                                                                        | `<= 0x05DC`: IEEE 802.3 frame. Contains the size of the data segment<br><br>`>= 0x0600`: Ethernet II frame. Contains the encapsulated type of the frame<br><br>`0x0800`: IPv4<br>`0x0806`: ARP<br>`0x86DD`: IPv6<br>`0x888E`: NAC<br>`0x8100`: VLAN tag<br>`0x0842`: Wake-on-LAN |
| Data                       | 46-1500B | The data segment of the frame. Padding can be added if necessary.                               | /                                                                                                                                                                                                                                                                                |
| F(rame) C(heck) S(equence) | 4B       | CRC algorithm to check error transmissions.                                                     | CRC-32                                                                                                                                                                                                                                                                           |

## Attack types

- **MAC spoofing** : Faking a source MAC address to impersonate a trusted device, bypass MAC filtering, or steal another host's DHCP lease (temporary IP assignment) or VLAN.
- **MAC flooding (CAM table overflow)** : Spamming random source MAC addresses until the switch's CAM table (the memory mapping MACs to physical ports) is full. The switch then acts like a hub and broadcasts traffic to every port.
- **VLAN hopping** : Breaking out of your VLAN to reach unauthorized networks.
  - **Switch spoofing** : Sending fake **DTP (Dynamic Trunking Protocol)** frames (a Cisco protocol that negotiates trunk links) to trick a switch port into carrying all VLANs.
  - **Double tagging** : Adding two **802.1Q** tags (the header that identifies a VLAN) so the first switch strips the outer tag and forwards the frame to the inner VLAN.
- **STP manipulation** : Sending fake **BPDUs** (switch control messages used to prevent network loops) with a lower priority to become the **Root Bridge** (the central reference switch) and reroute L2 traffic.

## Resilience

Standard Ethernet has no encryption or auth. Protections live on the switch:

- **Port Security (802.1X / MAC limiting)** : Forces devices to authenticate before accessing the port (**802.1X**) and caps allowed MAC addresses to stop CAM table overflows.
- **VLAN hopping protections** : Disable DTP, force static access ports, and stop using VLAN `1` as the native VLAN (the default untagged VLAN on trunk links).
- **BPDU Guard & Root Guard** : Shuts down ports receiving unexpected BPDUs and blocks rogue switches from taking over STP (Spanning Tree Protocol).
- **MACsec (IEEE 802.1AE)** : Optional L2 encryption and integrity check directly between two connected devices.