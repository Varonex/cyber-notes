# Open Systems Interconnection Model (OSI)

The Open Systems Interconnection (OSI) model is a theoretical model that organizes networking in layers.

|  #  | Layer        | PDU                             | Description                                                                                              | Well-known protocols                                                                   |
| :-: | ------------ | ------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
|  7  | Application  | Data                            | Network entrypoint for software apps.                                                                    | - HTTP/HTTPS<br>- DNS<br>- Kerberos<br>- LDAP/LDAPS<br>- SMB<br>- SSH<br>- SMTP<br>... |
|  6  | Presentation | Data                            | Data translation, serialization, compression and encryption to ensure interoperatibility.                | - TLS/SSL<br>- ASN.1<br>...                                                            |
|  5  | Session      | Data                            | Establishing, maintaining, synchronizing and terminating dialogues between remote apps.                  | - RPC<br>- NetBIOS                                                                     |
|  4  | Transport    | Segment (TCP)<br>Datagram (UDP) | Process-to-process communication using **ports**, segmentation, flow control and reliability management. | - TCP<br>- UDP<br>- QUIC<br>- SCTP<br>...                                              |
|  3  | Network      | Packet                          | Logical addressing and **routing** (determining the path) across interconnected networks.                | - IPv4<br>- IPv6<br>- ICMP<br>- IPSec<br>...                                           |
|  2  | Data Link    | Frame                           | Physical addressing (**MAC**), local media access control and transmission error detection (FCS/CRC).    | - Ethernet (802.3)<br>- Wi-Fi (802.11)<br>- ARP<br>- 802.1Q<br>...                     |
|  1  | Physical     | Bit                             | Raw transmission of bits as electrical, optical, or radio signals.                                       | - RJ45<br>- Fiber optics<br>- Radio waves<br>- USB<br>...                              |
