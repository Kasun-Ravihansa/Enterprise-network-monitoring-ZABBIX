# IP Addressing Scheme

## 1. Network Overview

This project uses a triangular WAN topology connecting three MikroTik CHR routers. Each router provides connectivity to a separate LAN segment. A dedicated management network is used for Zabbix monitoring.

## 2. Router Interface Addressing

| Router | Interface | Connection | IP Address | Subnet Mask |
|---|---|---|---|---|
| R1 | ether1 | Head Office LAN | 192.168.10.1 | /24 |
| R1 | ether2 | R1–R2 WAN | 10.0.12.1 | /30 |
| R1 | ether3 | R1–R3 WAN | 10.0.13.1 | /30 |
| R1 | ether4 | Management Network | 192.168.166.10 | /24 |
| R2 | ether1 | Branch 1 LAN | 192.168.20.1 | /24 |
| R2 | ether2 | R1–R2 WAN | 10.0.12.2 | /30 |
| R2 | ether3 | R2–R3 WAN | 10.0.23.1 | /30 |
| R3 | ether1 | Branch 2 LAN | 192.168.30.1 | /24 |
| R3 | ether2 | R1–R3 WAN | 10.0.13.2 | /30 |
| R3 | ether3 | R2–R3 WAN | 10.0.23.2 | /30 |

## 3. LAN Network Details

| Location | Network Address | Default Gateway | Subnet Mask |
|---|---|---|---|
| Head Office | 192.168.10.0/24 | 192.168.10.1 | 255.255.255.0 |
| Branch 1 | 192.168.20.0/24 | 192.168.20.1 | 255.255.255.0 |
| Branch 2 | 192.168.30.0/24 | 192.168.30.1 | 255.255.255.0 |

## 4. WAN Link Details

| WAN Link | Network Address | First Router IP | Second Router IP |
|---|---|---|---|
| R1–R2 | 10.0.12.0/30 | R1: 10.0.12.1 | R2: 10.0.12.2 |
| R1–R3 | 10.0.13.0/30 | R1: 10.0.13.1 | R3: 10.0.13.2 |
| R2–R3 | 10.0.23.0/30 | R2: 10.0.23.1 | R3: 10.0.23.2 |

## 5. Management Network

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| Ubuntu Zabbix Server | ens33 | 192.168.166.129/24 | Network Monitoring |
| R1 MikroTik CHR | ether4 | 192.168.166.10/24 | SNMP Monitoring |

## 6. Routing Information

- Dynamic routing protocol: OSPF
- WAN topology: Triangular
- Primary and alternate paths: Determined dynamically by OSPF
- Monitoring protocol: SNMP
- Availability monitoring: ICMP

## 7. Subnet Summary

| Network | Subnet | Usable IP Range | Broadcast |
|---|---|---|---|
| Head Office LAN | /24 | 192.168.10.1–192.168.10.254 | 192.168.10.255 |
| Branch 1 LAN | /24 | 192.168.20.1–192.168.20.254 | 192.168.20.255 |
| Branch 2 LAN | /24 | 192.168.30.1–192.168.30.254 | 192.168.30.255 |
| R1–R2 WAN | /30 | 10.0.12.1–10.0.12.2 | 10.0.12.3 |
| R1–R3 WAN | /30 | 10.0.13.1–10.0.13.2 | 10.0.13.3 |
| R2–R3 WAN | /30 | 10.0.23.1–10.0.23.2 | 10.0.23.3 |

---

**Note:** This addressing scheme documents the intended lab topology. Verify all interface assignments and IP addresses against the actual GNS3 and MikroTik configurations before publishing.