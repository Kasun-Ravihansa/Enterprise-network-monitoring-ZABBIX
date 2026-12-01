# Incident Report 03 – Multiple WAN Link Failure

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-003 |
| Incident Type | Multiple WAN Link Failure |
| Affected Links | R1–R2 and R1–R3 |
| Affected Interfaces | R1 ether2 and ether3 |
| Monitoring Platform | Zabbix |
| Routing Protocol | OSPF |
| Status | Resolved |

## 2. Failure Simulation

Both WAN interfaces on R1 were intentionally disabled.

Commands executed:

`/interface disable ether2`

`/interface disable ether3`

## 3. Expected Network Behavior

- Both direct WAN connections from R1 become unavailable.
- OSPF adjacencies over the affected links are lost.
- R1 loses its direct WAN connectivity to R2 and R3.
- Zabbix detects the affected interface failures.
- Connectivity is restored after the WAN interfaces are enabled again.

## 4. Monitoring and Detection

The Zabbix Problems page was checked for multiple interface failure alerts.

## 5. Recovery Procedure

Both WAN interfaces were restored.

Commands executed:

`/interface enable ether2`

`/interface enable ether3`

OSPF neighbor status, routing information and network connectivity were verified after restoration.

## 6. Final Result

The multiple WAN link failure simulation and full network recovery verification were completed successfully.

## 7. Evidence

- PH5-14-Multiple-WAN-Link-Failure.png
- PH5-15-Multiple-Interface-Down-Alerts.png
- PH5-16-Final-Network-Topology.png
- PH5-17-Final-OSPF-Status.png
- PH5-18-All-Routers-Available.png