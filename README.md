# JNET Packet Pro

Free network packet analyzer for Windows. See who talks to whom on your network, decode every packet
layer by layer, and get alerts when something looks wrong.

**[Download the latest version](https://github.com/eljouan/jnet-packet-pro/releases/latest)** · Windows 10 and 11, 64-bit · free for any use

![Network map](screens/map.png)

## What it does

- **Live capture** on any network interface, with an optional capture filter (tcpdump syntax).
- **Packets**: every frame decoded field by field (Ethernet, ARP, IPv4, IPv6, ICMP, IGMP, TCP, UDP, DNS,
  DHCP, HTTP, FTP, NTP, SSDP, TLS, QUIC), with the exact bytes of each field highlighted.
- **Network map**: the machines of your local network and the Internet servers they reach, with a timeline
  you can drag to focus on a time range.
- **Conversations**: every exchange between two machines, with volumes, duration and the server name.
- **Alerts**: new device on the network, MAC address change (possible ARP spoofing), port scan,
  cleartext credentials, bursts of DNS queries, outbound connections to sensitive ports.
- **Statistics**: throughput in and out, protocols, most active hosts, services by port.
- **Files**: open `.pcap` and `.pcapng` captures, save as `.pcap`.
- **Display filter**: `tcp.port == 443 && ip.addr == 192.168.1.20`, `dns || tls`, `dir == out`,
  `name contains "github"`.
- **Command line** for scripts: list interfaces, capture for a given time, print statistics, write a pcap file.
- English and French interface.

Encrypted traffic (HTTPS, TLS, QUIC) stays encrypted: JNET Packet Pro shows the endpoints, timing, volumes and
the announced server name, not the content. Host names come only from DNS answers seen on the network:
the program sends nothing of its own.

## Install

1. Install [Npcap](https://npcap.com) (free) with its default options. It lets Windows programs capture traffic.
2. Download `JNET-Packet-Pro-0.1.2-beta-windows-x64.zip` from the
   [releases page](https://github.com/eljouan/jnet-packet-pro/releases/latest) and unzip it.
3. Run `JNET-Packet-Pro.exe`. No installation is needed.

On first launch Windows may show "Windows protected your PC", because the program is new and its "EJ Works" signature is self-issued.
Click **More info**, then **Run anyway**.

## Quick start

The **Quick start** window opens the first time you run the program (button **Quick start** at the top right afterwards).

![Quick start](screens/quick-start.png)

1. Install Npcap, then start JNET Packet Pro.
2. Pick the network interface that carries your IP address (Wi-Fi or Ethernet).
3. Click **Start capture**. A capture filter is optional, for example `port 53` or `host 192.168.1.1`.
4. Click a packet to see each field and its bytes. The **Network map**, **Conversations**, **Alerts** and **Statistics** tabs give the overview.
5. Type a display filter such as `dns`, `tcp.port == 443` or `ip.addr == 192.168.1.20`. **Save** writes a `.pcap` file.
6. No traffic to look at yet? **See a demo session** in the Quick start window loads a sample.

Guide on the website: [eljouan.com/upstream/en/jnet-packet-pro](https://eljouan.com/upstream/en/jnet-packet-pro/#quick-start).

To check the download, compare its SHA-256 with the `SHA256SUMS` file of the release:

```
Get-FileHash .\JNET-Packet-Pro-0.1.2-beta-windows-x64.zip -Algorithm SHA256
```

## Screenshots

| Packets | Conversations |
|---|---|
| ![Packets](screens/packets.png) | ![Conversations](screens/flows.png) |
| **Alerts** | **Statistics** |
| ![Alerts](screens/alerts.png) | ![Statistics](screens/stats.png) |

## Command line

`JNET-Packet-Pro-CLI.exe`, in the same download, is the same program for the command prompt, PowerShell and scripts.

```
JNET-Packet-Pro-CLI.exe --list --lang en                         list capture interfaces
JNET-Packet-Pro-CLI.exe --live 1 --seconds 60 --stats --lang en  capture 60 s on interface 1, print a summary
JNET-Packet-Pro-CLI.exe --live 1 --bpf "port 53" --write dns.pcap
JNET-Packet-Pro-CLI.exe --read capture.pcap --filter "tls" --limit 50
JNET-Packet-Pro-CLI.exe --help --lang en
```

## Status

Version 0.1.2 is a beta. It has been tested on Windows 11 with live captures and capture files. Very large captures
and Linux have not been tested yet.

## Versions

Every version stays available on the [releases page](https://github.com/eljouan/jnet-packet-pro/releases).
The website always shows the latest one.

| Version | Date | What changed |
|---|---|---|
| [0.1.2-beta](https://github.com/eljouan/jnet-packet-pro/releases/tag/v0.1.2-beta) | 2026-12-01 | Quick start window, expanded About window, website moved to eljouan.com. |
| [0.1.1-beta](https://github.com/eljouan/jnet-packet-pro/releases/tag/v0.1.1-beta) | 2026-11-30 | Command line executable, output kept when redirected, translated command line help, visible About links. |

## Report a problem or ask for a feature

Open an [issue](https://github.com/eljouan/jnet-packet-pro/issues/new/choose). Please give your Windows version,
your Npcap version and what you did before the problem. Do not attach captures of networks that contain private
data: describe the traffic instead.

For a security problem, see [SECURITY.md](SECURITY.md).

## Responsible use

Use JNET Packet Pro only on your own network, or on a network you are authorized to monitor. Intercepting other
people's traffic without authorization is illegal in most countries.

## License

Free for any use, personal or professional. The program is distributed as an executable only; see
[LICENSE.txt](LICENSE.txt). It includes open source components listed in `THIRD-PARTY-NOTICES.txt` inside the download.

---

Made by [El Mehdi Jouan](https://eljouan.com) · EJ Works
