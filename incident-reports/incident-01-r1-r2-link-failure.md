# Incident Report 01 – R1 to R2 WAN Link Failure

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Incident Type | WAN Link Failure |
| Affected Link | R1 – R2 |
| Affected Interface | R1 ether2 |
| Monitoring Platform | Zabbix |
| Routing Protocol | OSPF |
| Status | Resolved |

## 2. Failure Simulation

The R1–R2 WAN connection was intentionally disabled to simulate a network link failure.

Command executed on R1:

`/interface disable ether2`

## 3. Expected Network Behavior

- The R1–R2 WAN connection becomes unavailable.
- The OSPF adjacency over the failed link is lost.
- Traffic between reachable networks is rerouted through R3, where an alternate path exists.
- Zabbix detects the interface failure and generates an alert if the configured trigger conditions are met.

## 4. Monitoring and Detection

The Zabbix Problems page was checked to verify interface failure detection.

The monitoring system successfully generated an alert for the affected link.

## 5. Recovery Procedure

The WAN interface was restored using:

`/interface enable ether2`

OSPF adjacency and network connectivity were verified after restoration.

## 6. Final Result

The failure simulation, alternate-path routing verification, Zabbix alert detection and network recovery checks were completed successfully.

## 7. Evidence

- PH5-04-R1-R2-Link-Failure.png
- PH5-05-OSPF-Failover-Through-R3.png
- PH5-08-Zabbix-Problem-Resolved.png