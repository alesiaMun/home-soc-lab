# Centralized Logging with Splunk

## Lab Objective

Implement a centralized logging solution to collect and analyze security events from an Ubuntu Server.

## Environment

- Ubuntu Desktop - Splunk Enterprise
- Ubuntu Server - Splunk Universal Forwarder
- VirtualBox - Virtualization platform
- Host-only network: 192.168.56.0/24

## Splunk Enterprise Configuration

- Installed Splunk Enterprise on Ubuntu Desktop.
- Configured Splunk to receive data from the Universal Forwarder.
- Accessed the Splunk Web interface.
### Splunk Enterprise Status
  ![Splunk Enterprise status](screenshots03/splunk-enterprise-status.png)
  
### Listening Ports

![Splunk listening ports](screenshots03/splunk-listening-ports1.png)
![Splunk listening ports](screenshots03/splunk-listening-ports2.png)

### Splunk Web Interface

![Splunk Web interface](screenshots03/splunk-web-interface.png)

## Universal Forwarder Configuration

- Installed Splunk Universal Forwarder on Ubuntu Server.
- Configured log forwarding to Splunk Enterprise.
- Verified that SSH authentication events were received successfully.

### Universal Forwarder Status

![Universal Forwarder status](screenshots03/forwarder-status.png)

### Active Forwarding Connection

![Active forwarding connection](screenshots03/forwarder-connection.png)

### Monitored Log Sources

![Monitored log sources](screenshots03/forwarder-monitored-inputs.png)

## Implementation and Troubleshooting

Encountered insufficient disk space on Ubuntu Desktop, which prevented Splunk from operating correctly.

Extended the virtual disk and resized the Linux partition to provide additional storage.

Successfully restored Splunk functionality and verified log collection.

### Disk Error

![Disk error](screenshots03/disk-space.png)

### Disk Space After Expansion

![Disk space](screenshots03/disk_space_after.png)

## Verification

- Splunk Enterprise service status.
- Splunk listening ports.
- Universal Forwarder service status.
- Forwarding connection status.
- SSH authentication events received in Splunk.

### SSH Authentication Events - All events

![SSH authentication events](screenshots03/ssh-events1.png)
### SSH Authentication Events - Accepted publickey

![SSH authentication events](screenshots03/ssh-events2.png)

## Future Improvements

- Learn Search Processing Language (SPL).
- Analyze successful and failed authentication attempts.
- Configure security alerts.
- Create security monitoring dashboards.
- Collect logs from additional endpoints.
