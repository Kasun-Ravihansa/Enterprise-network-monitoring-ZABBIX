# GNS3 Network Topology

## 1. Project Overview

The network infrastructure was designed and simulated using GNS3 with MikroTik Cloud Hosted Router (CHR) devices.

The topology represents a small enterprise network consisting of a Head Office and two branch networks interconnected through a redundant WAN architecture.

## 2. Network Components

| Component | Quantity | Description |
|---|---:|---|
| MikroTik CHR Routers | 3 | Enterprise routing |
| LAN Networks | 3 | Head Office and branch networks |
| WAN Connections | 3 | Inter-router connectivity |
| Ubuntu Server | 1 | Zabbix monitoring server |
| Zabbix | 1 | Network monitoring platform |

## 3. Router Configuration Overview

### R1 – Head Office Router

- Connects the Head Office LAN.
- Connects to R2 and R3 through separate WAN links.
- Provides a management interface for Zabbix monitoring.

### R2 – Branch 1 Router

- Connects Branch 1 LAN.
- Establishes WAN connections with R1 and R3.
- Participates in OSPF dynamic routing.

### R3 – Branch 2 Router

- Connects Branch 2 LAN.
- Establishes WAN connections with R1 and R2.
- Provides an alternate routing path during link failures.

## 4. WAN Architecture

The routers are interconnected using a triangular WAN topology:

- R1 ↔ R2
- R1 ↔ R3
- R2 ↔ R3

This architecture provides alternate paths between routers.

## 5. Routing Protocol

OSPF (Open Shortest Path First) is configured as the dynamic routing protocol.

The routing configuration allows routers to exchange network reachability information and select alternate paths when a WAN link becomes unavailable.

## 6. Network Monitoring

The Ubuntu Server hosts the Zabbix monitoring platform.

Monitoring capabilities include:

- SNMP-based router monitoring.
- ICMP availability monitoring.
- CPU and memory utilization monitoring.
- Network interface status and traffic monitoring.
- Trigger-based problem detection and alerting.

## 7. Failure Simulation and Recovery Testing

The following scenarios were tested:

1. R1–R2 WAN link failure.
2. OSPF failover through R3.
3. R1–R3 WAN link failure.
4. OSPF failover through R2.
5. Multiple WAN link failure.
6. Network recovery after restoring WAN connections.

Zabbix was used to observe interface availability and detect network problems.

## 8. Related Documentation

- [IP Addressing Scheme](ip-addressing-table.md)
- [Network Architecture Diagram](../architecture/network-architecture.png)