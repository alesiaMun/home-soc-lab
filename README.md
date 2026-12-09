# Home SOC Lab – Network Security and Centralized Logging

## Project Overview

This project is an ongoing hands-on cybersecurity lab designed to develop practical skills in networking, system administration, network security, security monitoring and centralized logging.

The lab is built using both physical and virtual machines and is gradually expanded as new technologies and security concepts are implemented, tested and documented.

## Lab Environment

| Device / Technology | Role |
|---|---|
| ASUS – Windows 11 Pro | Host machine, RDP server and network router |
| DELL – Windows 10 | Remote access and VPN client |
| Oracle VirtualBox | Virtualization platform |
| Ubuntu Desktop | Splunk Enterprise server |
| Ubuntu Server | Monitored endpoint, SSH server and VPN gateway |
| Splunk Universal Forwarder | Log collection and forwarding |
| WireGuard | Secure remote access VPN |

## Network Architecture

The lab combines physical and virtual networks to simulate a small IT infrastructure.

| Network | Subnet |
|---|---|
| Physical LAN | Private network |
| VirtualBox NAT | 10.0.2.0/24 |
| VirtualBox Host-only | 192.168.56.0/24 |
| WireGuard VPN | 10.10.10.0/24 |

Detailed network configuration and infrastructure updates are available in the Network Infrastructure chapter.

## Project Documentation

| Chapter | Description | Status |
|---|---|---|
| [01 – Network Infrastructure](01-network-infrastructure) | Virtual networks, IP addressing and connectivity | Completed |
| [02 – Server Administration and Hardening](02-server-administration-and-hardening) | SSH, key-based authentication and firewall configuration | Completed |
| [03 – Centralized Logging](03-centralized-logging) | Splunk Enterprise and Universal Forwarder configuration | Completed |
| [04 – Splunk Fundamentals](04-splunk-fundamentals) | Log analysis and SPL queries | Completed |
| [05 – Network Routing and Remote Access](05-network-routing-and-remote-access) | IPv4 forwarding, static routing, RDP and Windows event analysis | Completed |
| [06 – VPN and Secure Remote Access](06-vpn-and-secure-remote-access) | WireGuard, VPN gateway, split tunneling and secure service access | Completed |
| 07 – Network Traffic Analysis | Wireshark and network packet analysis | Planned |
| 08 – IDS/IPS and Network Security Monitoring | Suricata and network intrusion detection | Planned |
| 09 – Windows Event Monitoring | Windows event collection and analysis in
