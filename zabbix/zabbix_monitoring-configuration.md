# Zabbix Monitoring Configuration

## 1. Overview

Zabbix was deployed on an Ubuntu Server to monitor the enterprise network infrastructure.

The monitoring platform was integrated with MikroTik CHR routers using SNMP and ICMP.

## 2. Monitoring Architecture

| Component | Technology | Purpose |
|---|---|---|
| Monitoring Server | Ubuntu Server | Hosts Zabbix |
| Monitoring Platform | Zabbix | Centralized monitoring |
| Network Devices | MikroTik CHR | Routers being monitored |
| Device Monitoring | SNMP | Router metrics and interface information |
| Availability Monitoring | ICMP | Reachability and packet loss |

## 3. SNMP Integration

SNMP was configured on the MikroTik router to allow Zabbix to collect monitoring information.

The Zabbix host was configured with:

- Host name: R1 - Head Office Router
- Interface type: SNMP
- Management IP: 192.168.166.10
- SNMP version: Document the version configured in the lab
- Template: MikroTik by SNMP

**Security:** SNMP community credentials are intentionally excluded from this public documentation.

## 4. Monitoring Metrics

The following metrics were monitored:

### Availability Monitoring
- ICMP ping status
- ICMP packet loss
- ICMP response time

### System Monitoring
- CPU utilization
- Memory utilization

### Network Interface Monitoring
- Interface operational status
- Incoming network traffic
- Outgoing network traffic
- Interface availability

## 5. Trigger Configuration

Triggers were configured to identify network and system-related problems.

| Trigger Category | Monitoring Purpose |
|---|---|
| ICMP Unavailable | Detects router reachability failures |
| ICMP Packet Loss | Detects packet loss above the configured threshold |
| ICMP Response Time | Detects high network latency |
| CPU Utilization | Detects excessive CPU usage |
| Memory Utilization | Detects high memory usage |
| Interface Status | Detects network interface failures |

### ICMP Packet Loss Trigger

Configured expression:

`min(/Mikrotik by SNMP/icmppingloss,5m)>{$ICMP_LOSS_WARN}`

Configured warning threshold:

`{$ICMP_LOSS_WARN} = 20`

### ICMP Response Time Trigger

Configured expression:

`avg(/Mikrotik by SNMP/icmppingsec,5m)>{$ICMP_RESPONSE_TIME_WARN}`

### CPU Utilization Trigger

CPU utilization was monitored using SNMP discovery and trigger prototypes.

Configured critical threshold:

`{$CPU.UTIL.CRIT} = 90`

## 6. Dashboard Configuration

A Zabbix dashboard was configured to provide a centralized overview of network health.

The dashboard includes monitoring information such as:

- Host availability
- Network performance
- CPU utilization
- Memory utilization
- Network traffic
- Active problems and alerts

## 7. Alert Validation

The monitoring configuration was validated using controlled network failure simulations.

Test scenarios included:

1. R1–R2 WAN link failure.
2. R1–R3 WAN link failure.
3. Multiple WAN link failures.
4. Interface availability detection.
5. Network restoration and alert recovery.

Zabbix Problems and Latest Data pages were used to verify monitoring behavior.

## 8. Security Considerations

- SNMP community strings must not be published.
- Router passwords must be removed from exported configurations.
- Sensitive network credentials must be excluded from GitHub.
- Monitoring access should be restricted to authorized systems.