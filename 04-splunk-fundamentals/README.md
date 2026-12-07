# 04 – Splunk Fundamentals

## Overview

After configuring centralized logging, the next step was to learn how to search, filter and analyze the collected events using Splunk Search Processing Language (SPL).

The practical exercises were performed using authentication logs collected from the Ubuntu Server through the Splunk Universal Forwarder.

## 1. Search and Filtering

Filtering SSH events and identifying successful public key authentication attempts.

```spl
index=main sshd "Accepted publickey"
```

This search returns successful SSH authentications performed using public keys.

## 2. Statistical Analysis

Counting SSH events by host and sorting the results in descending order.

```spl
index=main sshd
| stats count AS ssh_events by host
| where ssh_events >= 5
| sort -ssh_events
```

This search combines aggregation, conditional filtering and sorting to identify hosts with at least five SSH events.

![SSH statistical analysis](screenshots04/ssh-statistical-analysis.png)

## 3. Data Transformation

Using the `eval` command to create new fields and categorize events based on defined conditions.

```spl
index=main sshd
| stats count AS ssh_events by host
| eval activity=if(ssh_events>=10,"High","Normal")
| table host ssh_events activity
| sort -ssh_events
```

The activity field classifies hosts based on the number of SSH events. The threshold is used for demonstration purposes and does not represent an actual security detection rule.

![SSH activity classification](screenshots04/ssh-activity-classification.png)

## 4. Field Extraction Using Regular Expressions

Extracting usernames and source IPv4 addresses from raw authentication logs using the `rex` command.

```spl
index=main sshd "Accepted publickey"
| rex field=_raw "for (?<username>\S+)"
| rex field=_raw "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| table _time host username src_ip
```

Extracting information from raw logs allows additional fields to be used for filtering, aggregation and further analysis.

![SSH field extraction](screenshots04/ssh-field-extraction.png)

## 5. Time-Based Analysis

Monitoring successful SSH authentications over time.

```spl
index=main sshd "Accepted publickey"
| rex field=_raw "for (?<username>\S+)"
| timechart span=1d count by username
```

The `timechart` command allows authentication activity to be visualized over time and can help identify changes in activity patterns.

![SSH authentication timeline](screenshots04/ssh-authentication-timeline.png)

## Skills Developed

- SPL search syntax and pipelines
- Event filtering and statistical aggregation
- Conditional filtering and data transformation
- Field extraction using regular expressions
- Time-based analysis and visualization
- Linux authentication log analysis

These exercises provide a foundation for further security monitoring, detection and incident investigation within the home SOC lab.
