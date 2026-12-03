# Network MAPper (nmap)

--8<-- "components/legal-disclaimers.md:active"

Network enumeration and scanning tool.
Scans the network to discover hosts and services.

```bash
nmap [OPTIONS] target_ip
```

## Top Options

- `-A` : Aggressive.
- `-e [e]` : Output interface.
- `--host-timeout [n]` : Timeout before discarding the host.
- `-iL` : Host input list.
- `--max-retries [n]` : Maximum amount of retries until discarding.
- `-n` : No dns resolution.
- `-O` : OS detection.
- `-oA/oN/oX [f]` : File output. Either **A**ll, **N**map format, or **X**ml.
- `--open` : Only list opened ports.
- `-p [p]` : Port range to scan. Can be fixed (`80`, `80,443`), a range (`1-1023`) or exhaustive (`-`).

- `-Pn` : No ping scan.
- `-PA/PS/PU[p]` : TCP **A**cknowledge, **S**yn, **U**dp ping scan for host discovery.

- `-sA/sF/sN/sS/sT/` : TCP **A**cknowledge, **F**in, **Null**, **S**yn, or Connect scan.
- `-sL` : List scan.
- `-sn` : No port scan.
- `-sU` : UDP scan (very long).
- `-sV` : Service and version scan.

  `-T {0,5}` : Timeframe. 0 being slow (less noisy), and 5 being very fast (a lot of noise). Above 3 can become error-prone.
- `--top-ports [n]` : Scans the `n` top ports.

!!! tip "Phases"
	- `-P(...)` means ping scan for host discovery.
	- `-s(...)` means scan technique. After host discovery.

## Host discovery

> **Goal** : Discover hosts without any port scanning.

```bash
# Ping scan.
nmap -sn 192.168.1.0/24

# TCP scan with ports. Does not scan ports per se, but allows scanning if the ICMP port is blocked by the target.
nmap -sn -PS22,80,443 192.168.1.0/24
```

## Service scanning

> **Goal** : Discover opened ports on the host.

```bash
# Fast full-port TCP SYN scan (skips ping & DNS, outputs only open ports)
nmap -sS -p- --min-rate 1000 --open -n -Pn 192.168.1.1

# Targeted UDP scan on the 20 most common ports (DNS, SNMP, NTP, DHCP...)
nmap -sU --top-ports 20 192.168.1.1
```

## Spoofing

> **Goal** : Spoof source addresses.

```bash
# IP spoofing.
# Does a quick echo request as 8.8.8.8 to all the range. 
nmap -S 8.8.8.8 -e eth0 -sn -PE 192.168.1.0/24

# MAC spoofing.
# 0 means random.
nmap --spoof-mac 0 ...
```

## Modulation

> **Goal** : Change values in the source header.

```bash
# MTU. mtu % 8 == 0.
nmap --mtu 8 ...

# TTL. Up to 255.
nmap --ttl 255 ...
```

!!! note "Multiple of 8"
	Nmap requires a mtu that can be divided by 8.