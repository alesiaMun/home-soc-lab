# Network Infrastructure
## Lab Objective - Configure a network environment to test, monitor and log security events 
 Created a lab environment consisting of a Windows host and two Ubuntu virtual machines.
  
## Virtual Network

<img width="606" height="107" alt="network-adapter" src="https://github.com/user-attachments/assets/6e708ec3-8d0d-4d8a-967a-3e06393b6237" />

Adapter 1: NAT
<p>Adapter 2: Host-only</p>
Host-only subnet: 192.168.56.0/24
<p></p>
<h4>PC 1 - Windows 11 Pro - Main</h4>
<p></p>
IP: 192.168.56.1
<p></p>
<img src="./screenshots/win-host-virtual-ip.png" alt="NAT configuration" width="600">

<h4>PC2 - Ubuntu Desktop 26.04.1 - Oracle VM</h4>
<p></p>
IP: 192.168.56.102
<p></p>

<h4>Server - Ubuntu Server - Oracle VM</h4>
<p></p>
IP: 192.168.56.101
<img src="./screenshots/ubuntu-server-ip.png" alt="NAT configuration" width="600">
## Commands used

- ipconfig /all -> view Windows network configuration

- ip -4 a -> view IPv4 addresses on Linux
  
- ip route -> view routing table
<img src="./screenshots/ubuntu-server-ip-route.png" alt="NAT configuration" width="600">

- ping -> test connectivity

Windows host pings Ubuntu desktop

  <img src="./screenshots/win-host-to-ubuntu-desktop-ping-test.png" alt="NAT configuration" width="600">

  Ubuntu desktop pings Ubuntu Server

  <img src="./screenshots/ubuntu-desktop-to-ubuntu-server-ping-test.png" alt="NAT configuration" width="600">

## Implementation and Troubleshooting

 Added a second network adapter (Host-only) in
VirtualBox for both Ubuntu virtual machines.

- NAT: provides Internet access.
- Host-only: allows communication between the
  virtual machines and the Windows host.

 Verified that all three devices belong to the same Host-only subnet.

 ## Infrastructure Update – Phase 2

The initial lab infrastructure was extended by adding a second physical device and enabling communication between the physical and virtual networks.

### Physical Network

- ASUS – Windows 11 Pro – Main host
- DELL – Windows 10 – Remote client
- Both devices are connected to the same physical router.
- DHCP reservations were configured for both physical devices.

### Updated Network Configuration

| Device | Interface | IP Address | Assignment |
|---|---|---|---|
| ASUS | Wi-Fi | ASUS_IP | DHCP reservation |
| ASUS | VirtualBox Host-only | 192.168.56.1 | Static |
| DELL | Wi-Fi | DELL_IP | DHCP reservation |
| Ubuntu Desktop | Host-only | 192.168.56.102 | Static |
| Ubuntu Server | Host-only | 192.168.56.101 | Static |
| Ubuntu Desktop | NAT | DHCP assigned | Dynamic |
| Ubuntu Server | NAT | DHCP assigned | Dynamic |

### Network Routing

The ASUS host acts as a router between the physical network and the VirtualBox Host-only network.

- IPv4 forwarding enabled on the ASUS host.
- Persistent static route configured on the DELL laptop.
- Persistent return routes configured on both Ubuntu virtual machines.
- Static IPv4 addresses configured on the Host-only interfaces.
- NAT interfaces retained for Internet access.

### Device Roles

| Device | Role |
|---|---|
| ASUS | Virtualization host, IPv4 routing, RDP server |
| DELL | Remote client and connectivity testing |
| Ubuntu Desktop | Splunk Enterprise (SIEM) |
| Ubuntu Server | SSH server and Splunk Universal Forwarder |

### Network Services

| Service | Protocol / Port | Destination |
|---|---|---|
| SSH | TCP 22 | Ubuntu Server |
| RDP | TCP/UDP 3389 | ASUS |
| Splunk Web | TCP 8000 | Ubuntu Desktop |
| Splunk Receiving | TCP 9997 | Ubuntu Desktop |

Access to these services is restricted through firewall rules.

For detailed routing configuration, firewall rules and connectivity testing, see [05 – Network Routing and Remote Access](../05-network-routing-and-remote-access/README.md).

Physical network IP addresses have been omitted for privacy reasons.

## Infrastructure Update – Phase 3

### VPN Network Integration

The existing infrastructure was extended with a WireGuard remote access VPN.

A dedicated VPN subnet was introduced to provide controlled access to selected services within the virtual environment.

| Network | Subnet | Purpose |
|---|---|---|
| Physical LAN | Private LAN | Physical device communication |
| VirtualBox NAT | 10.0.2.0/24 | Virtual machine internet access |
| VirtualBox Host-only | 192.168.56.0/24 | Internal lab communication |
| WireGuard VPN | 10.10.10.0/24 | Secure remote access |

### Updated Device Roles

| Device | Role | Host-only IP | VPN IP |
|---|---|---|---|
| ASUS | Physical Host / Router | 192.168.56.1 | N/A |
| Ubuntu Server | SSH Server / Log Source / VPN Gateway | 192.168.56.101 | 10.10.10.1 |
| Ubuntu Desktop | Splunk Enterprise Server | 192.168.56.102 | N/A |
| DELL | Physical Remote Access Client | N/A | 10.10.10.2 |

### VPN Routing and Access Control

Ubuntu Server now provides controlled routing between the WireGuard VPN and the Host-only network.

Persistent routes and restrictive firewall rules allow the VPN client to access SSH and Splunk Web without exposing the VPN service to the internet.

Split tunneling ensures that only selected destinations are routed through WireGuard.

For implementation details, see [06 – VPN and Secure Remote Access](../06-vpn-and-secure-remote-access).





