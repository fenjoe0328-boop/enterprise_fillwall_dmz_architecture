# enterprise_fillwall_dmz_architecture
Enterprise network segmentation lab featuring Inside/DMZ/Outside security zones, SNAT/DNAT policies, and Cisco ASA 5506.
# Enterprise Firewall & DMZ Network Architecture

## 1. Project Overview
This lab demonstrates a standard enterprise perimeter security architecture using a **Cisco ASA 5506-X** firewall. The network is segmented into three distinct security zones (**Inside**, **DMZ**, and **Outside**) to isolate public-facing servers from the internal corporate LAN while providing controlled internet access and external web publishing.

## 2. Network Topology
![Network Topology](屏幕截图 2026-11-28 192459.png)

## 3. IP Addressing & Security Zones

| Device | Interface | Security Zone | Security Level | IP Address | Subnet Mask |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ASA2** | `G0/0` | Outside | 0 | `200.1.1.1` | `255.255.255.0` |
| **ASA2** | `G0/1` | Inside | 100 | `192.168.10.1` | `255.255.255.0` |
| **ASA2** | `G0/2` | DMZ | 50 | `172.16.10.1` | `255.255.255.0` |
| **PC0** | `Fa0` | Inside LAN | - | `192.168.10.10` | `255.255.255.0` |
| **Server0** | `Fa0` | DMZ Web Server | - | `172.16.10.10` | `255.255.255.0` |
| **PC1** | `Fa0` | External User | - | `100.1.1.10` | `255.255.255.0` |

## 4. Key Security Policies Implemented
* **SNAT (PAT):** Configured dynamic interface PAT allowing internal users (`Inside`) and servers (`DMZ`) to access external networks.
* **DNAT (Port Forwarding):** Published the internal DMZ web server (`172.16.10.10:80`) to external users via public IP `200.1.1.100:8080`.
* **Access Control (ACL):** Applied an inbound ACL on the `Outside` interface permitting only HTTP traffic destined for the DMZ web server.
* **Lateral Movement Prevention:** Leveraged ASA security levels (`Inside: 100` vs `DMZ: 50`) to block any unsolicited traffic originating from the DMZ toward the internal LAN.
* **Stateful Inspection:** Enabled ICMP inspection in the global policy map to allow stateful ping replies.

## 5. Verification & Troubleshooting
* **Outbound Access:** Verified `PC0` can ping external host `100.1.1.10` via NAT.
* **External Web Access:** Verified `PC1` can access `http://200.1.1.100:8080`.
* **Zone Isolation:** Verified `Server0` is blocked from pinging `PC0`.
