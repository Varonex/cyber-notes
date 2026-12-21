# Dynamic Host Configuration Protocol (DHCP)

DHCP servers help in automatically providing IPv4 addresses within the network. Relays can be used to propagate the DHCP authority throughout subnets, as this protocol uses layer 3 broadcasts.

!!! note "Ports"
	- The server opens port `67`.
	- DHCP requests use `68 -> 67`.
	- DHCP replies use `67 -> 68`.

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
            <td colspan="8">OP</td>
            <td colspan="8">HTYPE</td>
            <td colspan="8">HLEN</td>
            <td colspan="8">Hops</td>
        </tr>
        <tr>
            <td>4</td>
            <td colspan="32">XID</td>
        </tr>
        <tr>
            <td>8</td>
            <td colspan="16">Secs</td>
            <td colspan="16">Flags</td>
        </tr>
        <tr>
            <td>12</td>
            <td colspan="32">Ciaddr</td>
        </tr>
        <tr>
            <td>16</td>
            <td colspan="32">Yiaddr</td>
        </tr>
        <tr>
            <td>20</td>
            <td colspan="32">Siaddr</td>
        </tr>
        <tr>
            <td>24</td>
            <td colspan="32">Giaddr</td>
        </tr>
        <tr>
            <td>28</td>
            <td colspan="32" rowspan="4">Chaddr</td>
        </tr>
        <tr><td>32</td></tr>
        <tr><td>36</td></tr>
        <tr><td>40</td></tr>
        <tr>
            <td>44</td>
            <td colspan="32" rowspan="4">Sname (64b)</td>
        </tr>
        <tr><td>48</td></tr>
        <tr><td>...</td></tr>
        <tr><td>104</td></tr>
        <tr>
            <td>108</td>
            <td colspan="32" rowspan="4">File (128b)</td>
        </tr>
        <tr><td>112</td></tr>
        <tr><td>...</td></tr>
        <tr><td>232</td></tr>
        <tr>
            <td>236</td>
            <td colspan="32">Magic Cookie (<code>63.82.53.63</code>)</td>
        </tr>
        <tr>
            <td>240</td>
            <td colspan="32">Options</td>
        </tr>
    </table>
</div>

| Field        | Length   | Description                                                                                                   | Value                                                                                                                                                                                                                                                            |
| ------------ | -------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OP           | 1B       | Type of packet. Either a request or a reply.                                                                  | `1` : Boot request<br>`2` : Boot reply                                                                                                                                                                                                                           |
| HTYPE        | 1B       | Data link layer technology type.                                                                              | `0x0001`: Ethernet                                                                                                                                                                                                                                               |
| HLEN         | 1B       | Length of hardware addresses in bytes.                                                                        | `6` for MAC addresses                                                                                                                                                                                                                                            |
| Hops         | 1B       | Counter incremented by DHCP relays. Number of hops done until the DHCP server was reached.                    | `0` (when sent), gets incremented for each relay                                                                                                                                                                                                                 |
| XID          | 4B       | Transaction ID chosen randomly by the client that will cover the entire DORA exchange.                        | Random 4B word.                                                                                                                                                                                                                                                  |
| Secs         | 2B       | Seconds elapsed since the client began the address acquisition/renewal process.                               | `0-65535`                                                                                                                                                                                                                                                        |
| Flags        | 2B       | Control flags. Determines whether to use broadcasting (addr aquisition) or not (address renewal).             | `0x8000`: Broadast<br>`0x0000`: Unicast                                                                                                                                                                                                                          |
| Ciaddr       | 4B       | Client IP address, if they have one already.                                                                  | IPv4 or `0.0.0.0` if the client has no address                                                                                                                                                                                                                   |
| Yiaddr       | 4B       | "Your IP address", address chosen by the DHCP server.                                                         | Assigned IPv4                                                                                                                                                                                                                                                    |
| Siaddr       | 4B       | Next server IP address used in network boot.                                                                  | IPv4 or `0.0.0.0`                                                                                                                                                                                                                                                |
| Giaddr       | 4B       | Gateway/Relay Ip address when DHCP requests go across subnets.                                                | IPv4 or `0.0.0.0`                                                                                                                                                                                                                                                |
| Chaddr       | 16B      | Client hardware address (MAC address padded with trailing 0).                                                 | 6B MAC + 10B `0x00`                                                                                                                                                                                                                                              |
| Sname        | 64B      | Optional server host name (legacy BOOTP/PXE field, usually empty).                                            | ASCII string or `0x00` padding                                                                                                                                                                                                                                   |
| File         | 128B     | Boot file name for diskless workstation (legacy BOOTP/PXE field, usually empty).                              | ASCII string or `0x00` padding                                                                                                                                                                                                                                   |
| Magic Cookie | 4B       | Fixed marker indicating the start of the DHCP Options field.                                                  | `63.82.53.63`                                                                                                                                                                                                                                                    |
| Options      | Variable | TLV (Type-Length-Value) settings: DORA message type (option `53`), subnet mask, gateway, DNS, lease time, ... | Variable TLV entries<br>Ends with `0xff`<br><br>See table below<br><br>Option 53 is the packetr type. It features:<br><br><br>Option 54 is the dhcp server IP. Since the client does broadcasts on broadcasts, it helps the servers to differentiate the replies |

| Option | Name                 | Description/Value                                                                                                                                                                                                                                                                                                                                                                           |
| ------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| #1     | Subnet mask          | /                                                                                                                                                                                                                                                                                                                                                                                           |
| #3     | Default gateway      | /                                                                                                                                                                                                                                                                                                                                                                                           |
| #6     | DNS                  | /                                                                                                                                                                                                                                                                                                                                                                                           |
| #12    | Hostname             | /                                                                                                                                                                                                                                                                                                                                                                                           |
| #15    | Domain name          | /                                                                                                                                                                                                                                                                                                                                                                                           |
| #28    | Broadcast address    | /                                                                                                                                                                                                                                                                                                                                                                                           |
| #42    | NTP server           | /                                                                                                                                                                                                                                                                                                                                                                                           |
| #50    | Requested IP address | The requested IP by the client (in requests and decline)                                                                                                                                                                                                                                                                                                                                    |
| #51    | Lease time           | Time in seconds                                                                                                                                                                                                                                                                                                                                                                             |
| #53    | Packet type          | `1`: DHCPDISCOVER (client wants an offer from server)<br>`2`: DHCPOFFER (server sends offer to client)<br>`3`: DHCPREQUEST (client accepts offer)<br>`4`: DHCPDECLINE (client declines, ip already attributed)<br>`5`: DHCPACK (server acknowledges)<br>`6`: DHCPNAK (server does not acknowledge)<br>`7`: DHCPRELEASE (client releases IP)<br>`8`: DHCPINFORM (client gets dns config etc) |
| #54    | DHCP address         | /                                                                                                                                                                                                                                                                                                                                                                                           |
| #255   | End                  | `0xff`                                                                                                                                                                                                                                                                                                                                                                                      |

## Patterns

### Initial Attribution

The client has no IP :

```plaintext
Other         Client                                                     Server
  |              |                                                          |  
  |              |===== First request ======================================|  
  |              |                                                          |  
  |<-------------+----- [BRD/DISCOVER], OP=1, #53=1 ----------------------->|  
  |              |      ciaddr=0.0.0.0 | yiaddr=0.0.0.0                     |  
  |              |                                                          |  
  |              |<---- [UNI/OFFER], OP=2, #53=2, #54=IP_DHCP --------------+  
  |              |      ciaddr=0.0.0.0 | yiaddr=IP_X                        |  
  |              |                                                          |  
  |<-------------+----- [BRD/REQUEST], OP=1, #53=3, #54=IP_DHCP ----------->|  
  |              |      #50=IP_X                                            |  
  |              |      ciaddr=0.0.0.0 | yiaddr=0.0.0.0                     |  
  |              |                                                          |  
  |              |<---- [UNI/ACK], OP=2, #53=5, #54=IP_DHCP ----------------+  
  |              |      ciaddr=0.0.0.0 | yiaddr=IP_X                        |  
  |              |                                                          |  
  |              |===== ARP probe to verify availability ===================|  
  |              |                                                          |  
  |<-------------+----- [ARP probe], IP=IP_X ------------------------------>|  
  |              |                                                          |  
  |              |===== IP is taken ========================================|  
  |              |                                                          |  
  +- [REPLY] --->|                                                          |  
  |              |                                                          |  
  |<-------------+----- [BRD/DECLINE], OP=1, #53=4, #54=IP_DHCP ----------->|  
  |              |      #50=IP_X                                            |  
  |              |      ciaddr=0.0.0.0 | yiaddr=0.0.0.0                     |  
  |              |                                                          |  
  |              | (DORA Redo)                                              |  
  |              |                                                          |  
  |              |===== IP is not taken ====================================|  
  |              |                                                          |  
  |<-------------+----- [ARP Gratuitous], IP_X ---------------------------->|  
  |              |                                                          |  
```

### Lease Renewal

The client has an IP but wants to renew it :

```plaintext
Other         Client                                                     Server
  |              |                                                          |  
  |              |===== T1 (50% of lease) ==================================|  
  |              |                                                          |  
  |              +----- [UNI/REQUEST], OP=1, #53=3 ------------------------>|  
  |              |      ciaddr=IP_X | yiaddr=0.0.0.0                        |  
  |              |                                                          |  
  |              |===== IP is accepted =====================================|  
  |              |                                                          |  
  |              |<---- [UNI/ACK], OP=2, #53=5, #54=IP_DHCP ----------------+  
  |              |      ciaddr=IP_X | yiaddr=IP_X                           |  
  |              |                                                          |  
  |              |===== T2 (87.5% of lease) ================================|  
  |              |                                                          |  
  |<-------------+----- [BRD/REQUEST], OP=1, #53=3 ------------------------>|  
  |              |      ciaddr=IP_X | yiaddr=0.0.0.0                        |  
  |              |                                                          |  
  |              |===== IP is accepted =====================================|  
  |              |                                                          |  
  |              |<---- [UNI/ACK], OP=2, #53=5, #54=IP_DHCP ----------------+  
  |              |      ciaddr=IP_X | yiaddr=IP_X                           |  
  |              |                                                          |  
  |              |===== IP is refused ======================================|  
  |              |                                                          |  
  |              |<---- [UNI/NAK], OP=2, #53=6, #54=IP_DHCP ----------------+  
  |              |      ciaddr=0.0.0.0 | yiaddr=0.0.0.0                     |  
  |              |                                                          |  
  |              | (DORA Redo)                                              |  
  |              |                                                          |  
```

### End of lease

The client wants to end their lease :

```plaintext
Client                                                     Server
   |                                                          |  
   |===== Release ============================================|  
   |                                                          |  
   +----- [UNI/RELEASE], OP=1, #53=7, #54=IP_DHCP ----------->|  
   |      ciaddr=IP_X | yiaddr=0.0.0.0                        |  
   |                                                          |  
```

### With a DHCP Relay

For any communication through a relay :

```plaintext
Client                    Relay (Router)                               Server
  |                             |                                         |  
  |===== Broadcast trapped =====|                                         |  
  |                             |                                         |  
  +----- [BRD/DISCOVER] ------->|                                         |  
  |      Src=0.0.0.0            |                                         |  
  |      giaddr=0.0.0.0         |                                         |  
  |                             |                                         |  
  |                             +----- [UNI/DISCOVER] ------------------->|  
  |                             |      Src=IP_Relay | Dst=IP_DHCP         |  
  |                             |      giaddr=IP_Relay                    |  
  |                             |                                         |  
  |                             |===== Server picks pool from giaddr =====|  
  |                             |                                         |  
  |                             |<---- [UNI/OFFER] -----------------------+  
  |                             |      Dst=IP_Relay | yiaddr=IP_X         |  
  |                             |                                         |  
  |<---- [UNI or BRD/OFFER] ----+                                         |  
  |      yiaddr=IP_X            |                                         |  
  |                             |                                         |  
```

## Attack Type

* **DHCP Starvation** : L'attaquant inonde le serveur de requêtes `DISCOVER` avec de fausses adresses MAC (`chaddr`, l'identifiant matériel du client dans le paquet DHCP) pour vider tout le stock d'adresses IP disponibles. Cela bloque les nouveaux arrivants (déni de service) et permet souvent de préparer l'attaque suivante.
* **Rogue DHCP Server** : Un faux serveur DHCP, placé par l'attaquant sur le réseau, répond plus vite que le vrai. Il attribue aux victimes une fausse passerelle ou un faux serveur DNS afin de faire passer leur trafic par sa propre machine (*Man-in-the-Middle*, interception de trafic).
* **Option Injection** : Via ce faux serveur, l'attaquant envoie des options DHCP piégées, comme l'option `#6` (serveur DNS), l'option `#121` (routes statiques vers des réseaux) ou l'option `#252` (WPAD, un mécanisme de configuration automatique de proxy), pour rediriger facilement le trafic des victimes.
* **DHCP Spoofing (`chaddr` Mismatch)** : L'attaquant envoie un paquet avec une vraie adresse MAC sur la trame réseau, mais inscrit une autre adresse MAC dans le champ `chaddr` du message DHCP. Cela permet de contourner certaines protections basiques du switch.
* **Forged `RELEASE` / `DECLINE`** : L'attaquant usurpe l'identité d'une victime pour envoyer un message `RELEASE` (libérer volontairement son bail IP) ou `DECLINE` (signaler un conflit d'IP), ce qui déconnecte la victime ou force le serveur à bloquer son adresse.

## Resilience

* **DHCP Snooping** : Une fonction de sécurité du switch qui sépare les ports en deux types : les ports *trusted* (de confiance, reliés au vrai serveur DHCP) et les ports *untrusted* (clients). Seuls les ports *trusted* ont le droit de répondre avec un `OFFER`, un `ACK` ou un `NAK`.
* **Port Security & Rate-Limiting** : Le *Port Security* limite le nombre d'adresses MAC autorisées sur une prise réseau, tandis que le *rate-limiting* plafonne le nombre de requêtes DHCP par seconde. Les deux ensemble bloquent efficacement le *DHCP Starvation*.
* **Vérification L2 / `chaddr`** : Le switch vérifie que l'adresse MAC source de la trame Ethernet (couche 2) est exactement la même que celle inscrite dans le champ `chaddr` du paquet DHCP, empêchant le *spoofing*.
* **IP Source Guard (IPSG)** : En s'appuyant sur la table de correspondance (*binding table*, qui associe chaque IP à une MAC et un port) créée par le *DHCP Snooping*, le switch bloque tout trafic sortant d'un client qui utiliserait une autre IP que celle qui lui a été attribuée.
* **Dynamic ARP Inspection (DAI)** : Le switch utilise la même table de correspondance pour vérifier les paquets ARP (résolution IP vers MAC), ce qui évite les attaques de spoofing souvent combinées aux attaques DHCP.
* **802.1X** : Un mécanisme d'authentification directement au niveau du port réseau qui oblige chaque machine ou utilisateur à prouver son identité avant même de pouvoir communiquer sur le LAN.
* **Sécurité des couches supérieures** : Désactiver WPAD sur les postes clients et activer des protocoles chiffrés ou signés comme DNSSEC (signature des réponses DNS), DoH/DoT (DNS chiffré) et TLS (chiffrement web) limite fortement les dégâts en cas de redirection.
