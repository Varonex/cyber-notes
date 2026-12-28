# Bash networking basics

--8<-- "components/legal-disclaimers.md:active"

--8<-- "components/legal-disclaimers.md:sniffing"

## MAC & IP

| Command          | Description                                                                                                           | Notable options                                                                                                                                                                                                                                                                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `arp`            | Displays the ARP table. Legacy command.                                                                               | `-a`: BSD format.<br>`-d [e]` : Add an entry.<br>`-D [a]` : Uses the specified hardware.<br>`-e` : Linux format.<br>`-f [f]` : Reads from a file, or from `/etc/ethers`.<br>`-i [i]` : Uses the specified interface.<br>`-p` : Protocol.<br>`-s [e]` : Deletes an entry.<br>`-v` : Verbose mode.                                                 |
| `ifconfig`       | Configuration tool for interfaces.                                                                                    | TODOI                                                                                                                                                                                                                                                                                                                                            |
| `ip [o]`         | Generic command to handle interfaces, ARP, routing, etc.                                                              | `-a` : All.<br>`-c` : Color.<br>`-d` : Complementary details.<br>`-f [f]` : IP family.<br>`-h` : Human-readable.<br>`-s` : Additionnal statistics depending on the context.<br>`-t` : Timestamp.<br>`-V` : Verbose mode.<br><br>`-4` : IPv4.<br>`-6` : IPv6.                                                                                     |
| `ping [i]`       | ICMP protocol.                                                                                                        | TODO<br>`-c [c]` : Max number of echo to send.<br>`-f(i)` : Flood ping.<br>`-H` : Reverse DNS resolution.<br>`-i [t]` : Time interval in seconds.<br>`-I [i]` : Interface to use.<br>`-p [p]` : Content of padding bytes in hexadecimal.<br>`-R` : Record route.<br>`-t [t]` : TTL.<br>`-T` : Record timestamp.<br>`-w [t]` : Timeout in millis. |
| `route`          | Configuration tool to handle the routing table.                                                                       | TODO                                                                                                                                                                                                                                                                                                                                             |
| `traceroute [i]` | Progressively sends ICMP packets to a specific destination. Progressively increaes TTL to identify all the middlemen. | TODO                                                                                                                                                                                                                                                                                                                                             |

### `ip [o]`

| Object       | Description                             | Subobject                                                                                                                                                                                |
| ------------ | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `a[ddress]`  | Handles IP-related operations.          | `add [i]` : Adds an IP.<br>`del [i]` : Deletes an IP.                                                                                                                                    |
| `h[elp]`     | Displays the help section.              |                                                                                                                                                                                          |
| `l[ink]`     | Handles interfaces & their MAC address. | `set [l]` : Handles the interface.                                                                                                                                                       |
| `r[oute]`    | Routing table.                          | `add [r]` : Adds a rule.<br>``                                                                                                                                                           |
| `n[eighbor]` | Table ARP.                              | `add` : Add an association.<br>`change` : Change an association.<br>`del` : Delete an association.<br>`flush` : Delete the entirety of the ARP table.<br>`show` : Display the ARP table. |

## DNS

| Command        | Description | Notable options |
| -------------- | ----------- | --------------- |
| `dig [n]`      |             |                 |
| `host [n]`     |             |                 |
| `nslookup [n]` |             |                 |

## TCP/UDP

| Command   | Description                                                                                        | Notable options |
| --------- | -------------------------------------------------------------------------------------------------- | --------------- |
| `nc`      | Simple TCP/UDP unencrypted server.                                                                 |                 |
| `ncat`    | Modern netcat implementation, handled my nmap. Can use SSL/TLS encryption alongside other options. |                 |
| `netstat` |                                                                                                    |                 |
| `ss`      | Modern alternative to netstat.                                                                     |                 |
| `openssl` |                                                                                                    |                 |
| `tcpdump` |                                                                                                    |                 |
| `tshark`  |                                                                                                    |                 |

## HTTP

| Command    | Description                                                                                                  | Notable options |
| ---------- | ------------------------------------------------------------------------------------------------------------ | --------------- |
| `curl [u]` | Handy tool to interact with webservers online, whether it is via HTTP(S), or any other protocol (smtp, ...). |                 |
| `wget [u]` | Tiny utility tool to make HTTP(S) requests alongside a few other types of requests.                          |                 |

## SSH

| Command           | Description                                                                                                   | Notable options |
| ----------------- | ------------------------------------------------------------------------------------------------------------- | --------------- |
| `scp [u]`         | SCP protocol based on SSH to quickly transfer files via CLI.                                                  |                 |
| `sftp [u]`        | SFTP protocol that uses SSH. Based on the same idea of FTP but it is not the same underlaying protocl at all. |                 |
| `ssh [u]`         | SSH protocol that inherits from TELNET, allowing remote shell connections.                                    |                 |
| `ssh-add`         |                                                                                                               |                 |
| `ssh-agent`       |                                                                                                               |                 |
| `ssh-copy-id [u]` | Copies the specified key to a remote server.                                                                  |                 |
| `ssh-keygen`      | Generate (pub, priv) key couple for SSH connections.                                                          |                 |
| `ssh-keyscan [s]` |                                                                                                               |                 |

## Firewall

| Command     | Description | Notable options |
| ----------- | ----------- | --------------- |
| `arptables` |             |                 |
| `ebtables`  |             |                 |
| `iptables`  |             |                 |
| `ip6tables` |             |                 |
| `nft`       |             |                 |
| `ufw`       |             |                 |
