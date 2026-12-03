# Server Administration and Hardening

## Lab Objective

Configure and secure an Ubuntu Server for remote administration.

## Environment

- Windows 11 Pro - SSH client
- Ubuntu Server - SSH server
- VirtualBox - Virtualization platform
- Host-only network: 192.168.56.0/24

## Server Administration

### SSH Configuration

- Configured the OpenSSH service.
  ![SSH service status](screenshots02/ssh-service-status.png)
- SSH Listening Port.
  ![SSH listening port](screenshots02/ssh-listening-port.png)  
- Investigated authentication issues using system logs.
  ![SSH_authenticationn_error](screenshots02/ssh-authentication-error.png)

## Server Hardening

### SSH Key-Based Authentication

- Generated an Ed25519 SSH key pair on Windows.
- Added the public key to the Ubuntu Server.
- Successfully tested key-based authentication.
- Password authentication was retained as a fallback.
  ![SSH connection](screenshots02/ssh-connection.png)

### Firewall Configuration

- Configured UFW on Ubuntu Server.
- Configured an SSH allow rule for the lab subnet (192.168.56.0/24).
  ![UFW firewall rules](screenshots02/ufw-rules.png)

## Commands Used

- ssh
- ssh-keygen
- systemctl
- journalctl
- ufw

## Implementation and Troubleshooting

Encountered an SSH authentication issue caused by an invalid password.

Used journalctl to investigate the authentication logs and identify the cause of the issue.

Successfully established a remote connection using the correct username.

## Future Improvements

- Disable SSH password authentication.
- Review user accounts and permissions.
- Audit firewall rules.
- Review unnecessary running services.

