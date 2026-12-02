# 🌐 Course 2: Bits & Bytes of Computer Networking

> Following data across a network, from physical signals to the applications people use.

## 🏗️ The TCP/IP Five-Layer Teaching Model

Some references combine the first two layers into a four-layer TCP/IP model. This five-layer version makes the physical and link functions easier to study separately.

| Layer | What it handles | Examples |
| --- | --- | --- |
| **5 — Application** | Network services used by applications. | HTTP, DNS, DHCP |
| **4 — Transport** | Communication between processes; ports identify services. | TCP, UDP |
| **3 — Network** | Logical addressing and routing between networks. | IP, routers |
| **2 — Data Link** | Local delivery in frames using hardware addresses. | Ethernet, Wi-Fi, switches |
| **1 — Physical** | Signals carried over copper, fiber, or radio. | Cables, radio waves |

When data is sent, each layer adds information needed by the next step. At the receiving end, the process is reversed.

```mermaid
flowchart LR
    A[Application data] --> T[Transport segment]
    T --> N[IP packet]
    N --> L[Link frame]
    L --> P[Physical signals]
```

### 🔌 Devices and Addressing

| Item | Role |
| --- | --- |
| **Switch** | Forwards local network frames toward the device identified by its MAC address. |
| **Router** | Forwards IP packets between networks. A home router often also provides Wi-Fi, DHCP, NAT, and firewall features. |
| **Modem or ONT** | Connects the local network to the internet service provider over the provider's access technology. |
| **IPv4 / IPv6** | IP addressing formats. IPv4 uses 32 bits; IPv6 uses 128 bits. |
| **Subnet mask / CIDR prefix** | Identifies which part of an IP address refers to the network and which part identifies a host. |
| **NAT** | Translates addresses between networks; home routers commonly share a public IPv4 address among private devices. |
| **ARP** | On an IPv4 local network, resolves a next-hop IPv4 address to a link-layer address. |

### 🤝 TCP and UDP

- **TCP:** Connection-oriented and provides ordered, reliable delivery. A common connection setup uses **SYN → SYN-ACK → ACK**.
- **UDP:** Connectionless, with less delivery overhead. Applications choose it when they need its characteristics and handle any required reliability themselves.

## 📘 Common Ports and Protocols

These are common default ports; administrators can configure services to use others.

| Protocol | Common port(s) | Purpose |
| --- | --- | --- |
| **DNS** | 53 (UDP and TCP) | Resolves names to IP addresses. |
| **HTTP / HTTPS** | 80 / 443 | Web traffic; HTTPS protects the connection with TLS. |
| **SSH** | 22 | Secure remote command-line access. |
| **RDP** | 3389 | Remote Desktop Protocol, commonly used for Windows remote access. |
| **DHCP** | 67 / 68 (UDP) | Assigns network configuration automatically to clients. |

## 🔍 A Simple Network Troubleshooting Ladder

1. Check the device's Wi-Fi or Ethernet connection and confirm it has an IP address.
2. Test the local router or default gateway.
3. Test a known external IP address to check basic internet reachability.
4. Resolve a domain name with `nslookup` or `dig`. If IP connectivity works but name lookup fails, investigate DNS.
5. Use `traceroute` (or `tracert` on Windows) to see where a route may stop responding.

| Tool | Example | What it helps check |
| --- | --- | --- |
| `ping` | `ping 8.8.8.8` | Whether a destination responds to ICMP. A blocked response alone does not prove the host is down. |
| `ipconfig` / `ip addr` | `ipconfig` or `ip addr` | Local IP configuration on Windows or Linux. |
| `nslookup` / `dig` | `nslookup example.com` | DNS resolution. |
| `tracert` / `traceroute` | `tracert example.com` | The network hops toward a destination. |

## 📝 My Personal "Net" Notes

- **Networking is deep:** This was the toughest module for me to wrap my head around. I spent extra time in **Packet Tracer** just to see the 3-way handshake happen in real-time.
- **The "Why":** Understanding how a switch differs from a router changed how I look at my own home setup. It’s not just "the Wi-Fi box"—it’s a multi-layered gateway.
- **Troubleshooting:** Now, when the internet is down, my first instinct isn't to restart the router; it's to `ping 8.8.8.8` and check the DNS resolution.

## ✅ Key Takeaways

- MAC addresses help deliver frames on a local link; IP addresses support routing between networks.
- TCP, UDP, DNS, DHCP, and common ports describe different parts of network communication.
- Troubleshoot from the local device outward, and separate basic IP reachability from DNS problems.
