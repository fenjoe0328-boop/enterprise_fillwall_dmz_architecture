# Enterprise Perimeter Firewall & DMZ Security Architecture

## 1. Project Overview
A three-zone enterprise perimeter security lab built on **Cisco ASA 5506-X** in Cisco Packet Tracer. The design segments traffic into **Inside**, **DMZ**, and **Outside** zones to isolate public-facing web services from the internal LAN using stateful inspection, Object NAT, and least-privilege ACLs.

## 2. Network Topology & Addressing
![Uploading 屏幕截图 2026-11-28 192459.png…]()


| Device | Interface | Zone / VLAN | Security Level | IP Address |
| :--- | :--- | :--- | :--- | :--- |
| **ASA 5506-X** | `Gig1/1` | `inside` | `100` | `192.168.10.1 /24` |
| **ASA 5506-X** | `Gig1/2` | `outside` | `0` | `200.1.1.1 /24` |
| **ASA 5506-X** | `Gig1/3` | `dmz` | `50` | `172.16.10.1 /24` |
| **Router0 (ISP)** | `Gig0/1` / `Gig0/0` | Public Transit / Ext | - | `200.1.1.2 /24` & `100.1.1.1 /24` |
| **PC0** | `Fa0` | Inside (`VLAN 10`) | - | `192.168.10.10 /24` |
| **Server0** | `Fa0` | DMZ (`VLAN 20`) | - | `172.16.10.10 /24` (NAT: `200.1.1.100`) |
| **PC1** | `Fa0` | Outside | - | `100.1.1.10 /24` |

## 3. Core Security Policies
* **Outbound Access (SNAT + Stateful Inspection):** Dynamic PAT translates internal/DMZ subnets to `200.1.1.1`, paired with global `inspect icmp` to allow stateful ping replies.
* **Web Publishing (Static DNAT + Inbound ACL):** 1-to-1 Static NAT exposes `172.16.10.10` as `200.1.1.100`, controlled by an `outside` inbound ACL permitting only HTTP (`TCP/80`) to the server's real IP.
* **Lateral Movement Prevention:** ASA security levels (`DMZ: 50` → `Inside: 100`) drop unsolicited traffic from the DMZ to the internal LAN by default.

## 4. Repository Files
* **Lab Topology File:** [`asa-dmz-lab.pkt`](./asa-dmz-lab.pkt) *(Open with Cisco Packet Tracer)*
* **Firewall Running Config:** [`asa5506-config.txt`](./asa5506-config.txt) *(Full Cisco ASA 5506-X CLI configuration)*

## 5. Verification Results

| Test Case | Flow | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| **SNAT Outbound** | `PC0` → `ping 100.1.1.10` | Reply received via PAT | **Passed** |
| **DNAT Web Access** | `PC1` → `http://200.1.1.100` | Web page loaded via Static NAT & ACL | **Passed** |
| **DMZ Isolation** | `Server0` → `ping 192.168.10.10` | `Request timed out` (Blocked) | **Passed** |

## 6. Troubleshooting Highlights
* **License Constraint (ASA 5505 → 5506-X):** Hit `Trunk port is not supported with this license` on ASA 5505; migrated to ASA 5506-X dedicated Layer 3 ports paired with `Switch2` Access ports (`VLAN 10` / `VLAN 20`).
* **Cross-Vendor & CLI Adaptation:** Translated Huawei eNSP policy workflows (`route-static`, `security-policy`, `nat-policy`) to Cisco ASA Object NAT and adapted port-level Static PAT to 1-to-1 Static NAT due to simulator CLI limits.
* **Layer 1 & Layer 2 Isolation:** Used hop-by-hop ping to resolve default `VLAN 1` drops on `Switch2` uplinks, swapped interface IPs on `Router0`, and a straight-through cable mismatch between two Layer 3 devices (replaced with a crossover cable).
* **ACL Implicit Deny:** Restored ASA-to-Router reachability after discovering the inbound `outside` ACL activated an implicit `deny ip any any` that dropped transit ICMP packets.
