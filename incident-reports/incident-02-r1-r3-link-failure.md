# Incident Report 02 – R1 to R3 WAN Link Failure

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC-002 |
| Incident Type | WAN Link Failure |
| Affected Link | R1 – R3 |
| Affected Interface | R1 ether3 |
| Monitoring Platform | Zabbix |
| Routing Protocol | OSPF |
| Status | Resolved |

## 2. Failure Simulation

The R1–R3 WAN connection was intentionally disabled.

Command executed on R1:

`/interface disable ether3`

## 3. Expected Network Behavior

- The direct R1–R3 connection becomes unavailable.
- The OSPF adjacency over the failed link is lost.
- Traffic to R3 networks can use the alternate path through R2, where routing permits.
- Zabbix detects the affected interface failure.

## 4. Monitoring and Detection

The Zabbix Problems page was checked for the interface-down alert.

The failure was detected by Zabbix.

## 5. Recovery Procedure

The interface was restored using:

`/interface enable ether3`

OSPF neighbor status and connectivity were checked after restoration.

## 6. Final Result

The R1–R3 link failure, alternate-path routing verification, Zabbix alert detection and network recovery checks were completed successfully.

## 7. Evidence

- PH5-09-R1-R3-Link-Failure.png
- PH5-10-OSPF-Failover-Through-R2.png
- PH5-13-Zabbix-Recovery-Alert.png