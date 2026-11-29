# Enterprise Perimeter Firewall & DMZ Security Architecture

## 1. Project Overview
This project demonstrates the design, implementation, and troubleshooting of a three-zone enterprise perimeter security architecture using a **Cisco ASA 5506-X** firewall in Cisco Packet Tracer. The network is segmented into **Inside**, **DMZ**, and **Outside** zones to isolate public-facing web services from the internal corporate LAN while enforcing stateful inspection, NAT policies, and least-privilege access control.

## 2. Network Topology
<img width="1074" height="482" alt="屏幕截图 2026-11-28 192459" src="https://github.com/user-attachments/assets/af621316-e02e-4662-9138-674876d8319d" />


### Device Roles & Addressing Plan

| Device | Role | Interface | Security Zone / VLAN | Security Level | IP Address / Mask |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ASA 5506-X** | Perimeter Firewall | `Gig1/1` | `inside` | `100` | `192.168.10.1 /24` |
| **ASA 5506-X** | Perimeter Firewall | `Gig1/2` | `outside` | `0` | `200.1.1.1 /24` |
| **ASA 5506-X** | Perimeter Firewall | `Gig1/3` | `dmz` | `50` | `172.16.10.1 /24` |
| **Switch2** | Aggregation Switch | `Fa0/3` | `VLAN 10` (Access) | - | Connects to ASA `Gig1/1` |
| **Switch2** | Aggregation Switch | `Fa0/4` | `VLAN 20` (Access) | - | Connects to ASA `Gig1/3` |
| **Router0 (2911)** | Simulated ISP Router | `Gig0/1` | Public Transit | - | `200.1.1.2 /24` |
| **Router0 (2911)** | Simulated ISP Router | `Gig0/0` | External Network | - | `100.1.1.1 /24` |
| **PC0** | Internal Employee Host | `Fa0` | Inside LAN (`VLAN 10`) | - | `192.168.10.10 /24` (GW: `192.168.10.1`) |
| **Server0** | DMZ Web Server (HTTP) | `Fa0` | DMZ (`VLAN 20`) | - | `172.16.10.10 /24` (GW: `172.16.10.1`) |
| **PC1** | External Internet User | `Fa0` | Outside Network | - | `100.1.1.10 /24` (GW: `100.1.1.1`) |

---

## 3. Architecture & Traffic Flow Principles

1. **Outbound Internet Access (Inside → Outside | SNAT + Stateful Inspection)**
   * Traffic originating from `inside` (Security Level `100`) to `outside` (Security Level `0`) is permitted by default under ASA's high-to-low security model.
   * **Dynamic PAT (SNAT)** translates internal private addresses (`192.168.10.0/24`) to the firewall's `outside` interface IP (`200.1.1.1`), allowing `Router0` (ISP) to route packets without needing any static routes for private subnets.
   * **ICMP Inspection (`inspect icmp`)** tracks outbound ping sessions in the state table so return echo-replies are automatically permitted back into the LAN.

2. **Public Web Server Publishing (Outside → DMZ | Static DNAT + Inbound ACL)**
   * Traffic from `outside` (`0`) to `dmz` (`50`) is denied by default (low-to-high).
   * **1-to-1 Static NAT (DNAT)** maps the public IP `200.1.1.100` to the internal DMZ web server `172.16.10.10`.
   * An inbound ACL (`OUTSIDE_TO_DMZ`) applied on `outside` explicitly permits HTTP (`TCP/80`) traffic targeting the server's **real private IP** (`172.16.10.10`), following Cisco ASA 8.3+ NAT/ACL processing order.

3. **Lateral Movement Prevention (DMZ → Inside | Zone Isolation)**
   * If the public-facing `Server0` (`dmz`, level `50`) is compromised, any unsolicited traffic directed toward `PC0` (`inside`, level `100`) is silently dropped by the firewall, containing the blast radius within the DMZ.

---

## 4. Final Verified Configuration

### Cisco ASA 5506-X (`ASA2`)
```cisco
enable
configure terminal
hostname ASA2

! --- 1. Layer 3 Interface & Security Zone Configuration ---
interface GigabitEthernet1/1
 nameif inside
 security-level 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface GigabitEthernet1/2
 nameif outside
 security-level 0
 ip address 200.1.1.1 255.255.255.0
 no shutdown
exit

interface GigabitEthernet1/3
 nameif dmz
 security-level 50
 ip address 172.16.10.1 255.255.255.0
 no shutdown
exit

! --- 2. Default Route to ISP Router ---
route outside 0.0.0.0 0.0.0.0 200.1.1.2

! --- 3. Object NAT (SNAT & Static DNAT) ---
object network INSIDE_NET
 subnet 192.168.10.0 255.255.255.0
 nat (inside,outside) dynamic interface
exit

object network DMZ_NET
 subnet 172.16.10.0 255.255.255.0
 nat (dmz,outside) dynamic interface
exit

object network WEB_SERVER
 host 172.16.10.10
 nat (dmz,outside) static 200.1.1.100
exit

! --- 4. Inbound Access Control List on Outside Interface ---
access-list OUTSIDE_TO_DMZ extended permit tcp any host 172.16.10.10 eq www
access-list OUTSIDE_TO_DMZ extended permit icmp any any
access-group OUTSIDE_TO_DMZ in interface outside

! --- 5. Global Stateful ICMP Inspection ---
policy-map global_policy
 class inspection_default
  inspect icmp
 exit
exit

end
write memory
