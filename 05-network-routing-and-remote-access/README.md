# 05 – Network Routing and Remote Access

## Objective

The objective of this stage was to extend the existing virtual lab by integrating a physical device, configuring remote access, enabling communication between separate networks and implementing firewall restrictions.

## 1. Physical Network Configuration

Two physical devices were used:

- ASUS – Windows 11 Pro, VirtualBox host.
- DELL – Windows 10, remote client.

Both devices were connected to the same physical network. DHCP reservations were configured on the router to ensure consistent IP addressing.

The ASUS laptop was configured to act as an intermediate router between the physical network and the VirtualBox Host-only network.

## 2. Remote Desktop Configuration

Remote Desktop was enabled on the Windows 11 host.

The following security measures were implemented:

- A dedicated standard local user account (`rdp-test`).
- Network Level Authentication (NLA).
- Restricted inbound RDP firewall rules based on the client's IP address.
- No external port forwarding configured for RDP.

![RDP Firewall Scope](screenshots05/rdp-firewall-scope.png)

A successful RDP connection was established from the DELL laptop to the ASUS host.

![Successful RDP Connection](screenshots05/rdp-successful-connection.png)

## 3. Windows Authentication Log Analysis

Windows Event Viewer was used to identify and analyze events generated during the RDP session.

### Windows Security Logs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4634 | Account logoff |
| 4647 | User-initiated logoff |
| 4778 | Session reconnection |
| 4779 | Session disconnection |

Event ID 4624 with Logon Type 10 (RemoteInteractive) was identified and analyzed.

The Logon ID was used to correlate authentication and logoff events associated with the same logon session.

![Successful RDP Logon](screenshots05/rdp-successful-logon-event.png)

### Remote Desktop Services Logs

Additional events were investigated under:

- TerminalServices-RemoteConnectionManager/Operational
- TerminalServices-LocalSessionManager/Operational

| Event ID | Description |
|---|---|
| 1149 | RDP authentication event |
| 21 | Successful session logon |
| 22 | Shell start notification |
| 23 | Successful session logoff |
| 24 | Session disconnection |
| 25 | Session reconnection |

These logs provided additional information about RDP authentication and session activity.

## 4. IPv4 Forwarding

IPv4 forwarding was enabled on the Windows host to allow communication between the physical and virtual networks.

The relevant network interfaces were identified using:

```powershell
Get-NetIPInterface -AddressFamily IPv4
```

Forwarding was enabled only on the Wi-Fi and VirtualBox Host-only interfaces.

```powershell
Set-NetIPInterface -InterfaceIndex 13 -AddressFamily IPv4 -Forwarding Enabled

Set-NetIPInterface -InterfaceIndex 16 -AddressFamily IPv4 -Forwarding Enabled
```

![IPv4 Forwarding](screenshots05/ipv4-forwarding-enabled.png)

## 5. Static Routing

A static route was configured on the DELL laptop to reach the VirtualBox Host-only network through the ASUS host.

```powershell
route -p add 192.168.56.0 mask 255.255.255.0 ASUS_IP
```

Return routes were configured on both Ubuntu virtual machines to ensure bidirectional communication.

The initial routes were configured using:

```bash
sudo ip route add DELL_IP/32 via 192.168.56.1 dev enp0s8
```

After successful connectivity testing, the routes were made persistent using:

- Netplan on Ubuntu Server.
- NetworkManager on Ubuntu Desktop.

Connectivity was verified using ICMP and TCP port testing.

![Physical to Virtual Connectivity](screenshots05/physical-to-virtual-connectivity.png)

## 6. Firewall Configuration and Hardening

### Ubuntu Server

During connectivity testing, an existing unrestricted SSH firewall rule was identified.

The rule was removed and SSH access was restricted to:

- The VirtualBox Host-only subnet.
- The authorized physical client.

![Restricted SSH Access](screenshots05/ufw-restricted-ssh-access.png)

### Ubuntu Desktop – Splunk Enterprise

UFW was enabled with the following default policies:

- Deny incoming connections.
- Allow outgoing connections.

Access to Splunk services was restricted according to their purpose.

| Port | Service | Authorized Source |
|---|---|---|
| 8000/TCP | Splunk Web | ASUS and DELL |
| 9997/TCP | Splunk Receiving | Ubuntu Server |

![Splunk Firewall Rules](screenshots05/splunk-ufw-rules.png)

## 7. Troubleshooting – DHCP Address Change

During persistent network configuration, the Host-only IP address of Ubuntu Server changed from `192.168.56.101` to `192.168.56.103`.

This created a potential connectivity issue because the existing firewall rules depended on specific IP addresses.

To prevent further address changes, static IPv4 addresses were configured on both virtual machines.

| Device | Host-only IP Address |
|---|---|
| ASUS | 192.168.56.1 |
| Ubuntu Server | 192.168.56.101 |
| Ubuntu Desktop | 192.168.56.102 |

The VirtualBox Host-only DHCP server was disabled, while DHCP remained enabled on the NAT interfaces.

The default gateway continued to use the NAT interface for internet connectivity.

## 8. Splunk Remote Access

After configuring routing and firewall rules, Splunk Enterprise became accessible from the physical client.

Connectivity was verified using:

```powershell
Test-NetConnection 192.168.56.102 -Port 8000
```

Log collection from Ubuntu Server was also verified using SPL:

```spl
index=main host="linkacademy-ls" earliest=-15m
```

![Splunk Remote Access](screenshots05/splunk-remote-access.png)

## 9. Splunk Automatic Startup

Splunk Enterprise was configured to start automatically using systemd and the dedicated `splunk` user account.

```bash
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk
```

The service status was verified using:

```bash
systemctl status Splunkd
```

![Splunk Automatic Startup](screenshots05/splunk-boot-start.png)

## 10. Skills Practiced

- Remote Desktop configuration and hardening
- Windows authentication log analysis
- Event correlation using Logon ID
- IPv4 forwarding and static routing
- Persistent Linux network configuration
- DHCP and static IP addressing
- Firewall configuration and access restrictions
- Network connectivity troubleshooting
- Linux service management using systemd
- Remote SIEM access

## Outcome

The lab was extended beyond the virtual environment by integrating a physical client and establishing communication between separate networks.

Remote access, persistent routing, firewall restrictions and centralized Linux log collection were implemented, providing the foundation for Windows event monitoring in the next stage.

Physical network IP addresses and sensitive information have been anonymized or omitted for privacy reasons.
