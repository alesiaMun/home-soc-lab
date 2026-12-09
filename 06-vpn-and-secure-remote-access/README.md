# 06 – VPN and Secure Remote Access

## Objective

Implement a secure remote access VPN using WireGuard, allowing a physical Windows client to access selected services within the virtual lab infrastructure.

## 1. VPN Architecture

WireGuard was deployed on Ubuntu Server, with the physical DELL laptop acting as the VPN client.

| Device | VPN IP Address | Role |
|---|---|---|
| Ubuntu Server | 10.10.10.1/24 | VPN Server / Gateway |
| DELL – Windows 10 | 10.10.10.2/24 | VPN Client |
| ASUS – Windows 11 | N/A | Intermediate Router |
| Ubuntu Desktop | N/A | Splunk Enterprise Server |

The existing routing infrastructure was used to establish communication between the physical client and the virtual VPN server.

No internet-facing port forwarding was required.

## 2. WireGuard Configuration

- Installed WireGuard on Ubuntu Server and Windows.
- Generated individual public and private key pairs.
- Configured the `wg0` virtual network interface.
- Configured peer authentication and VPN IP addresses.
- Configured UDP port 51820 for WireGuard communication.
- Restricted incoming VPN traffic using UFW.
- Established and verified the VPN handshake.

![WireGuard Server Status](screenshots06/wireguard-server-status.png)

![VPN Connectivity](screenshots06/wireguard-vpn-connectivity.png)

## 3. Troubleshooting VPN Connectivity

During the initial configuration, the VPN interface was active, but the handshake could not be established.

The following troubleshooting steps were performed:

- Verified network connectivity and routing.
- Checked UDP listening ports.
- Reviewed UFW rules and firewall logs.
- Captured incoming WireGuard traffic using `tcpdump`.
- Identified repeated handshake initiation packets without a server response.
- Enabled WireGuard kernel debugging.
- Identified the `Invalid MAC of handshake` error.

**Root cause:** An incorrect character in the server's public key configured on the Windows client.

After correcting the public key, the VPN handshake was successfully established.

## 4. SSH Access Through VPN

SSH connectivity was tested using the VPN address of Ubuntu Server.

The `SSH_CONNECTION` environment variable was used to confirm that the connection originated from the client's VPN IP address.

![SSH over VPN](screenshots06/ssh-over-vpn.png)

Traffic was captured on both the Host-only and WireGuard interfaces to observe the difference between encapsulated WireGuard traffic and the SSH traffic inside the VPN tunnel.

![VPN Traffic Analysis](screenshots06/vpn-traffic-analysis1.png)
![VPN Traffic Analysis](screenshots06/vpn-traffic-analysispng2.png)

## 5. VPN Gateway and IP Forwarding

Ubuntu Server was configured to act as a gateway between the VPN network and the Host-only network.

- Enabled persistent IPv4 forwarding.
- Configured restrictive UFW forwarding rules.
- Added a persistent return route on Ubuntu Desktop.
- Allowed the VPN client to access Splunk Web on TCP port 8000.

Direct routing was implemented without NAT to preserve the original VPN client IP address.

![VPN Gateway Forwarding](screenshots06/vpn-gateway-forwarding.png)

## 6. Splunk Access Through VPN

The WireGuard client configuration was extended to include the Splunk server's IP address.

Connectivity was verified using PowerShell and browser access.

![Splunk Access over VPN](screenshots06/splunk-access-over-vpn.png)

Packet captures on the `wg0` and `enp0s8` interfaces confirmed that Ubuntu Server was forwarding traffic between the VPN and Host-only networks.

![VPN Forwarded Traffic](screenshots06/vpn-forwarded-traffic.png)

## 7. Split Tunneling

Split tunneling was implemented to route only selected destinations through the VPN:

| Destination | Service |
|---|---|
| 10.10.10.1/32 | SSH access to Ubuntu Server |
| 192.168.56.102/32 | Splunk Web access |

Other network and internet traffic continues to use the existing network infrastructure.

## 8. Configuration Persistence

WireGuard was configured to start automatically using the `wg-quick@wg0` systemd service.

Routing, IP forwarding and firewall configurations were made persistent.

VPN connectivity and service availability were successfully tested after restarting Ubuntu Server.

![WireGuard Boot Start](screenshots06/wireguard-boot-start.png)

## 9. Security Considerations

- Public-key-based peer authentication.
- Restricted firewall access.
- Limited VPN destinations.
- No internet-facing VPN port forwarding.
- Private keys stored locally and excluded from the repository.
- Original VPN client IP addresses preserved through direct routing.

WireGuard encryption terminates at the VPN gateway. End-to-end encryption for Splunk Web would require HTTPS.

The existing direct access paths remain available for lab testing.

## Tools and Technologies

- WireGuard
- Ubuntu Server
- Windows PowerShell
- UFW
- tcpdump
- systemd
- NetworkManager
- sysctl
- SSH
- Splunk Enterprise

## Outcome

Successfully implemented and tested a remote access VPN integrated into the existing physical and virtual network infrastructure, including secure SSH access, controlled service forwarding, split tunneling and persistent configuration.
