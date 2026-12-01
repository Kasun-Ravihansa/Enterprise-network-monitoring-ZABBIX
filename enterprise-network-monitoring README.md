# Enterprise Network Monitoring Using Zabbix

<p align="center">
  <strong>Enterprise Network Monitoring | SNMP | OSPF | MikroTik CHR | GNS3</strong>
</p>

## Project Overview

This project demonstrates the design, implementation, and monitoring of a simulated enterprise network infrastructure using GNS3, MikroTik CHR routers, and Zabbix.

A triangular WAN topology connects three routers representing a Head Office and two branch networks. OSPF provides dynamic routing and alternate paths during WAN link failures.

An Ubuntu-based Zabbix monitoring server is integrated with the network to monitor device availability, system performance, network interfaces, and traffic using SNMP and ICMP.

The project also includes controlled network failure simulations, alert validation, OSPF failover verification, and network recovery testing.

## Network Architecture

![Enterprise Network Architecture](architecture/network-architecture.png)

### Network Topology

The simulated infrastructure consists of:

- R1 – Head Office Router
- R2 – Branch 1 Router
- R3 – Branch 2 Router
- Three LAN segments
- Three interconnected WAN links
- Ubuntu Zabbix Monitoring Server

The WAN links form a triangular topology:

- R1 ↔ R2
- R1 ↔ R3
- R2 ↔ R3

## Technologies Used

| Technology | Purpose |
|---|---|
| GNS3 | Network simulation |
| MikroTik CHR | Router infrastructure |
| OSPF | Dynamic routing and alternate paths |
| Ubuntu Server | Monitoring server platform |
| Zabbix | Network monitoring and alerting |
| SNMP | Router performance and interface monitoring |
| ICMP | Availability, latency and packet-loss monitoring |
| VMware | Virtualization environment |

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | ether1 – LAN | 192.168.10.1/24 |
| R1 | ether2 – R2 WAN | 10.0.12.1/30 |
| R1 | ether3 – R3 WAN | 10.0.13.1/30 |
| R1 | ether4 – Management | 192.168.166.10/24 |
| R2 | ether1 – LAN | 192.168.20.1/24 |
| R2 | ether2 – R1 WAN | 10.0.12.2/30 |
| R2 | ether3 – R3 WAN | 10.0.23.1/30 |
| R3 | ether1 – LAN | 192.168.30.1/24 |
| R3 | ether2 – R1 WAN | 10.0.13.2/30 |
| R3 | ether3 – R2 WAN | 10.0.23.2/30 |

### Monitoring Server

| Component | IP Address |
|---|---|
| Ubuntu Zabbix Server | 192.168.166.129 |
| R1 Management Interface | 192.168.166.10 |

Refer to [IP Addressing Scheme](gns3/ip-addressing-table.md) for the complete addressing plan.

## Monitoring Implementation

Zabbix was configured to monitor the MikroTik router using SNMP and ICMP.

### Availability Monitoring

- ICMP ping availability
- ICMP packet loss
- ICMP response time

### System Performance Monitoring

- CPU utilization
- Memory utilization

### Network Interface Monitoring

- Interface operational status
- Incoming network traffic
- Outgoing network traffic
- Interface availability

### Alerting and Triggers

Monitoring triggers were configured to identify conditions such as:

- Router unavailability
- High packet loss
- Increased network response time
- High CPU utilization
- Network interface failures

### Dashboard

A centralized Zabbix dashboard provides visibility into network availability, performance metrics, interface traffic, and active problems.

## Network Failure Simulation and Testing

Controlled failure scenarios were performed to validate network resilience and monitoring behavior.

| Test Scenario | Expected / Verified Behavior |
|---|---|
| R1–R2 WAN failure | OSPF alternate path through R3 |
| R1–R3 WAN failure | OSPF alternate path through R2 |
| Multiple WAN link failures | Loss of R1's direct WAN connectivity |
| Interface failure monitoring | Zabbix interface-down alert |
| WAN link restoration | OSPF adjacency and connectivity recovery |
| Alert recovery | Zabbix problem resolution |

The tests demonstrated how dynamic routing and centralized monitoring can help identify and respond to network failures.

## Project Structure

```text
enterprise-network-monitoring/
│
├── architecture/
│   ├── network-architecture.drawio
│   └── network-architecture.png
│
├── gns3/
│   ├── router-configs/
│   ├── topology-description.md
│   └── ip-addressing-table.md
│
├── zabbix/
│   ├── templates/
│   ├── triggers/
│   ├── dashboards/
│   └── monitoring-configuration.md
│
├── screenshots/
│
├── documentation/
│   ├── installation/
│   ├── configuration/
│   └── testing/
│
├── incident-reports/
│   ├── incident-01-r1-r2-link-failure.md
│   ├── incident-02-r1-r3-link-failure.md
│   └── incident-03-multiple-wan-failure.md
│
├── README.md
└── .gitignore
```

## Evidence and Screenshots

Screenshots and supporting evidence are available in the `screenshots/` directory.

The evidence includes:

- GNS3 network topology
- MikroTik router configurations
- Zabbix host and SNMP configuration
- Latest monitoring data
- Trigger configurations
- Zabbix dashboard
- WAN link failure alerts
- OSPF failover verification
- Network recovery results

## Documentation

- [GNS3 Topology Description](gns3/topology-description.md)
- [IP Addressing Scheme](gns3/ip-addressing-table.md)
- [Zabbix Monitoring Configuration](zabbix/monitoring-configuration.md)

## Security Considerations

- Router credentials are excluded from public documentation.
- SNMP community strings must not be exposed.
- Sensitive configuration values must be removed before publishing.
- Virtual machine disk files and unnecessary large project files should not be committed to the repository.

## Learning Outcomes

Through this project, I gained practical experience in:

- Enterprise network topology design
- MikroTik router configuration
- OSPF dynamic routing
- SNMP-based network monitoring
- Zabbix trigger and alert configuration
- Network performance monitoring
- WAN failure simulation
- OSPF failover and network recovery validation
- Technical documentation and incident reporting

## Project Status

**Implementation and failure-recovery testing completed.**

Documentation and GitHub portfolio preparation are in progress.

## Author

**Kasun Ravihansa**

Undergraduate – Network Technology

Interested in Network Engineering, IT Infrastructure, Network Monitoring, and Cybersecurity.