# Washington spanning tree and trunk checkpoint

**December 15, 2026 · Cisco Packet Tracer 9.0.1**

## Goal

Give the first Washington access switch two uplinks without a Layer 2 loop, distribute the preferred path across the two distribution switches, and allow only the VLANs planned for this pilot on its three trunks.

## Spanning tree results

| Preferred root | Backup | VLANs | WA-ASW-01 root port | WA-ASW-01 alternate |
| --- | --- | --- | --- | --- |
| WA-DSW-01 | WA-DSW-02 | 10 (Engineering), 30 (HR), 50 (IT Administration), 99 (Management), 999 (reserved) | Fa0/23 | Fa0/24 |
| WA-DSW-02 | WA-DSW-01 | 20 (Operations), 40 (Finance), 60 (Servers), 70 (Guest) | Fa0/24 | Fa0/23 |

Configured base priority 4096 on each preferred root and 8192 on the other distribution switch. The CLI displays the base priority plus the VLAN ID. For example, the VLAN 20 root priority is 4116 and the backup priority is 8212. The normal access port roles were observed for all nine VLANs, and verified again after restricting the trunks.

Per VLAN, the configuration pattern on the distribution switch is:

```text
configure terminal
spanning-tree vlan <VLAN-ID> priority <4096-or-8192>
end
show spanning-tree vlan <VLAN-ID>
```

This splits the preferred paths by VLAN. It does not measure traffic load or configure a default gateway. When adding redundant gateways, choose the active gateway to match the preferred Layer 2 path where appropriate.

## VLAN 20 controlled uplink test

| State | WA-ASW-01 result | Root bridge |
| --- | --- | --- |
| Before | Fa0/24 Root/FWD, Fa0/23 Alternate/BLK, cost 19 | WA-DSW-02, priority 4116 |
| Fa0/24 shut down | Fa0/23 changed from Root/LRN to Root/FWD, cost 38 | WA-DSW-02, unchanged |
| Fa0/24 re-enabled | Operator confirmed the recovery check; later captured access outputs show Fa0/24 forwarding VLAN 20 again | WA-DSW-02 in the baseline and failover captures |

The higher path cost comes from the extra link through WA-DSW-01. The test verifies STP path failover, not uninterrupted endpoint traffic, application availability, or convergence time. A separate [VLAN 10 test](WA-STP-vlan10-baseline.md) already demonstrated the reverse uplink direction. No failover claim is made for the other VLANs.

## Trunk allowlists

| Link | Endpoint A | Endpoint B |
| --- | --- | --- |
| Distribution peer trunk | WA-DSW-01 Fa0/24 | WA-DSW-02 Fa0/24 |
| First access uplink | WA-DSW-01 Fa0/1 | WA-ASW-01 Fa0/23 |
| Second access uplink | WA-DSW-02 Fa0/1 | WA-ASW-01 Fa0/24 |

Each endpoint is an operational 802.1Q trunk. The allowed list is `1,10,20,30,40,50,60,70,99,999` on all six ports, replacing the original wide allowlist. Native VLAN remains **1**. VLAN 999 is reserved for a planned native VLAN change; it was not made native or assigned an IP subnet in this session.

```text
configure terminal
interface fastEthernet <port>
switchport trunk allowed vlan 1,10,20,30,40,50,60,70,99,999
end
show interfaces trunk
```

Each listed VLAN was active on the checked trunks. After STP settled, both ends of the distribution peer trunk showed all ten allowed VLANs forwarding. At the access switch, each planned VLAN forwarded only on its expected uplink; VLAN 1 also appeared on both access forwarding lists. That does not imply forwarding on the far side of both links for VLAN 1.

## Troubleshooting and save

- The first VLAN 20 priority command named VLAN 29. Reset the unintended priority with `no spanning-tree vlan 29 priority`, then configured and verified VLAN 20.
- Changing a trunk allowlist briefly left VLANs absent from the forwarding section even though they were allowed and active. Re-ran the trunk and per-VLAN commands after STP settled. Earlier CLI output remained on screen and did not reflect the new port state.
- Checked switch hostnames before interpreting repeated port numbers. WA-ASW-01 Fa0/24 is a different link from distribution Fa0/24.
- Saved the current state with `copy running-config startup-config` on both distribution switches and WA-ASW-01. The operator confirmed saving the Packet Tracer project after the final allowlist checks. No restart persistence test was run.

## Evidence

- [VLAN 10 and VLAN 20 use different access uplinks](../screenshots/22-WA-STP-vlan10-and-vlan20-paths.png)
- [VLAN 20 alternate uplink forwarding at path cost 38](../screenshots/23-WA-STP-vlan20-failover.png)
- [VLAN 999 backup priority 9191 on WA-DSW-02](../screenshots/24-WA-STP-vlan999-backup.png)
- [Restricted distribution trunk forwarding on WA-DSW-01](../screenshots/25-WA-distribution-trunk-dsw01.png)
- [Restricted distribution trunk forwarding on WA-DSW-02](../screenshots/26-WA-distribution-trunk-dsw02.png)
- [Both restricted access trunks and final forwarding groups](../screenshots/27-WA-final-access-trunks.png)

## Resume point

The first Washington access switch pilot is ready for the next design step. Check the coordinated native VLAN plan before changing either end of a trunk. Then assign test endpoints and configure and validate the first VLAN gateway and its redundancy. Endpoint traffic, HSRP, inter-VLAN routing policy, remaining access switches, and branch sites are not verified by this checkpoint.
