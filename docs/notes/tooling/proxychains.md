# Proxychains

Redirects the traffic from a command to another tunnel (socks4, socks5, http). Only handles TCP.

```bash
proxychains [OPTIONS] [COMMAND]
```

!!! warning "Compatibility"
	Not all software are compatible with ProxyChains. It uses `LD_PRELOAD` to hook on the socket and redirect the traffic. Some softwares won't behave accordingly and send the traffic via the normal intended socket.

!!! warning "TCP-only"
	Proxychains only redirects TCP traffic.

## Top Options

- `-f [f]` : Specifies a config file.
- `-q` : Quiet mode.

## Usage

> **Goal** : Use another binary and redirect the traffic.

```bash
proxychains impacket-get
```