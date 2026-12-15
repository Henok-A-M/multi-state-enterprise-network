# Washington VLAN design and VTP checkpoint — Step 47

## Approved addressing plan

| VLAN | Name | Intended subnet |
| --- | --- | --- |
| 10 | ENGINEERING | 10.10.10.0/24 |
| 20 | OPERATIONS | 10.10.20.0/24 |
| 30 | HR | 10.10.30.0/24 |
| 40 | FINANCE | 10.10.40.0/24 |
| 50 | IT_ADMIN | 10.10.50.0/24 |
| 60 | SERVERS | 10.10.60.0/24 |
| 70 | GUEST | 10.10.70.0/24 |
| 99 | MANAGEMENT | 10.10.99.0/24 |
| 999 | NATIVE_UNUSED | None |

All nine VLANs created and shown active in WA-DSW-02 CLI output (show vlan brief). No endpoint ports assigned to these VLANs yet. Subnets are planned; no SVIs or default gateways configured for them. VLAN 999 has been created but is not yet configured as the native VLAN on trunks.

## VTP inspection — WA-ASW-01

Commands executed: show vlan brief; show vtp status.

Observed results:
- VTP version 1, operating mode Server, empty domain name.
- Configuration revision 0; five existing VLANs (1, 1002–1005).
- Pruning disabled; VTP V2 mode disabled.
- Nine departmental/design VLANs on DSW-02 are not present on ASW-01.

## Proposed design — not implemented

Use VTP Transparent mode on participating Layer 2 switches, with explicitly managed local VLAN databases, to reduce the risk of unintended automatic database changes. Transparent mode does not automatically apply received VLAN updates; it may forward VTP messages depending on version and configuration. WA-ASW-01 was subsequently configured with `vtp mode transparent`; the user verified `VTP Operating Mode : Transparent` using `do show vtp status`. WA-DSW-02 was then configured with `vtp mode transparent` and the user reported completion after being instructed to verify the mode. A fresh CLI screenshot confirmed WA-DSW-02 in Transparent mode, VTP configuration revision 0, and all nine planned VLANs (10, 20, 30, 40, 50, 60, 70, 99, 999) remain active. Fourteen VLANs exist including five defaults. WA-DSW-01 screenshot has now confirmed Transparent mode, configuration revision 0, and only the five default VLANs (1 and 1002–1005). Departmental VLANs were not present at inspection; subsequent creation was confirmed by the user.

## Historical resume instructions

Step 48 completed on WA-ASW-01 with user-confirmed verification. Step 54 completed: WA-ASW-01 screenshot of `do show vlan brief` verified VLANs 10, 20, 30, 40, 50, 60, 70, 99, and 999 all active, in addition to defaults. No endpoint access ports assigned to these VLANs. Step 55 screenshot verified `do show interface trunk` on WA-ASW-01: Fa0/23 and Fa0/24 both show mode on, 802.1Q encapsulation, trunking status, native VLAN 1, allowed range 1–1005; VLANs 1,10,20,30,40,50,60,70,99,999 appear in both the allowed/active and STP forwarding/not pruned lists. This confirms VLAN availability on both access switch trunks; it does not verify end-to-end traffic or physical failover. First attempts with `show interface trunk brief` returned invalid input; corrected command worked. Next inspect per-VLAN STP state and design a controlled L2 redundancy test, while preserving separate routed core layer. Explain only commands not previously reviewed. Inspect and configure VTP policy on both distribution switches, verify local VLAN databases, create missing VLANs where required, then implement controlled trunk VLAN lists, native VLAN consistency, STP, SVIs and HSRP. VLAN propagation, tagged endpoint traffic and Layer 2 failover have not been validated.

## Historical persistence and evidence

Core and distribution routing configurations were saved at the previous milestone. Saving subsequent trunk, VLAN, and VTP changes has not yet been confirmed. The VTP Transparent confirmation was reported by the user; no new screenshot has been uploaded for this step. Selected CLI screenshots are uploaded and linked below. The Packet Tracer project file is still pending.

## Visual evidence

### DSW 02 VLAN database

![20-WA-DSW-02-VLAN-database](../screenshots/20-WA-DSW-02-VLAN-database.png)
### ASW 01 VTP baseline

![21-WA-ASW-01-VTP-baseline](../screenshots/21-WA-ASW-01-VTP-baseline.png)

[Complete screenshot index](../screenshots/README.md)

## December 15 checkpoint

The three pilot trunks now have matching explicit allowed VLANs, and the preferred Spanning Tree paths were verified for all nine planned VLANs on WA-ASW-01. VLAN 999 is reserved and is **not** the current native VLAN; the native VLAN remains 1. See the [current test record](../testing/WA-STP-and-trunk-checkpoint.md) for results, evidence, and the next step.
