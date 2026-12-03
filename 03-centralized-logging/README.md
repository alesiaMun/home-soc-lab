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

## Universal Forwarder Configuration

- Installed Splunk Universal Forwarder on Ubuntu Server.
- Configured log forwarding to Splunk Enterprise.
- Verified that SSH authentication events were received successfully.

## Implementation and Troubleshooting

Encountered insufficient disk space on Ubuntu Desktop, which prevented Splunk from operating correctly.

Extended the virtual disk and resized the Linux partition to provide additional storage.

Successfully restored Splunk functionality and verified log collection.

## Verification

- Splunk Enterprise service status.
- Splunk listening ports.
- Universal Forwarder service status.
- Forwarding connection status.
- SSH authentication events received in Splunk.

## Future Improvements

- Learn Search Processing Language (SPL).
- Analyze successful and failed authentication attempts.
- Configure security alerts.
- Create security monitoring dashboards.
- Collect logs from additional endpoints.
