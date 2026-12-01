# Network Infrastructure
## Lab Objective - Configure a network environment to test, monitor and log security events 
 Created a lab environment consisting of a Windows host and two Ubuntu virtual machines.
  
## Virtual Network

Adapter 1: NAT
<p>Adapter 2: Host-only</p>
Host-only subnet: 192.168.56.0/24
<p></p>
<h4>PC 1 - Windows 11 Pro - Main</h4>
<p></p>
IP: 192.168.56.1
<p></p>


<h4>PC2 - Ubuntu Desktop 26.04.1 - Oracle VM</h4>
<p></p>
IP: 192.168.56.102
<p></p>

<h4>Server - Ubuntu Server - Oracle VM</h4>
<p></p>
IP: 192.168.56.101

## Commands used

- ipconfig /all -> view Windows network configuration

- ip -4 a -> view IPv4 addresses on Linux
  
- ip route -> view routing table

- ping -> test connectivity 

## Implementation and Troubleshooting

 Added a second network adapter (Host-only) in
VirtualBox for both Ubuntu virtual machines.

- NAT: provides Internet access.
- Host-only: allows communication between the
  virtual machines and the Windows host.

  Checked that all devices are in the same network. 




