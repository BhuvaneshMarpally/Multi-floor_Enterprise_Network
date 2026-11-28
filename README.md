# Multi-Floor Enterprise Network

A Cisco Packet Tracer enterprise campus-network project for a three-floor Web Development building. The network separates departments into VLANs, uses Layer 3 core switches for inter-VLAN routing, and connects the campus to an ISP-facing edge router.

## Project Overview

The network is organized into three floors:

- **First Floor:** Management, Sales and Client Relations, and HR
- **Second Floor:** Web Development, QA and Testing, and UI/UX Design
- **Third Floor:** IT and Support, and Server and Hosting

The design includes eight departmental VLANs, two Layer 3 core switches, six floor/access switches, an edge router, and an ISP router.
## Topology Images

- [Network Topology](https://bhuvaneshmarpally.github.io/Multi-floor_Enterprise_Network/Multi-floor_Enterprise_Network.html)

### Topology 1

![Network Topology 1](Topology1.png)

### Topology 2

![Network Topology 2](Topology.svg)

## Network Devices

- [Each_Device_Configuration](https://bhuvaneshmarpally.github.io/Multi-floor_Enterprise_Network/Each_Device_Configuration.html)

| Device | Role |
|---|---|
| EDGE-R1 | Cisco 2911 edge router; campus routing, OSPF, NAT/PAT, and ISP default route |
| Router0 | ISP-side router |
| CORE-SW1 | Layer 3 core switch; preferred HSRP gateway |
| CORE-SW2 | Layer 3 core switch; standby HSRP peer |
| F1-SW1, F1-SW2 | First-floor access switches |
| F2-SW1, F2-SW2 | Second-floor access switches |
| F3-SW1, F3-SW2 | Third-floor access switches |

## VLAN and Department Plan

| VLAN ID | VLAN Name / Department | Subnet | HSRP Virtual Gateway |
|---:|---|---|---|
| 10 | MGNT — Management | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Sales | `192.168.20.0/24` | `192.168.20.1` |
| 30 | HR | `192.168.30.0/24` | `192.168.30.1` |
| 40 | DEV — Web Development | `192.168.40.0/24` | `192.168.40.1` |
| 50 | QA | `192.168.50.0/24` | `192.168.50.1` |
| 60 | UI/UX | `192.168.60.0/24` | `192.168.60.1` |
| 70 | IT | `192.168.70.0/24` | `192.168.70.1` |
| 80 | SERVER — Server and Hosting | `192.168.80.0/24` | `192.168.80.1` |

The core switch SVI addresses are:

- **CORE-SW1:** `192.168.<VLAN-ID>.2/24`
- **CORE-SW2:** `192.168.<VLAN-ID>.3/24`

The DHCP pools advertise the corresponding `.1` virtual gateway and `192.168.80.80` as the DNS server.

## Technologies Implemented

- **VLANs:** Eight logical departmental networks.
- **802.1Q Trunking:** Trunk links between the core and access switches.
- **VTP:** VLAN database distribution across the switches. The VTP domain name is `WEB-DEV`.
- **Layer 3 Switching and SVIs:** Inter-VLAN routing on the core switches.
- **HSRP:** Redundant virtual default gateways, with CORE-SW1 configured as the preferred switch.
- **DHCP:** VLAN-specific address pools and excluded address ranges.
- **OSPF:** OSPF process 1 in area 0 between the edge router and the core switches; the edge router originates the default route.
- **NAT Overload (PAT):** Translates campus private addresses using the edge router's ISP-facing interface.
- **Static Default Route:** Sends unknown destinations from the edge router toward the ISP.

## Point-to-Point and ISP Addressing

| Link | Addressing |
|---|---|
| EDGE-R1 ↔ CORE-SW1 | `192.168.9.0/30` — EDGE-R1: `192.168.9.2`, CORE-SW1: `192.168.9.1` |
| EDGE-R1 ↔ CORE-SW2 | `192.168.9.4/30` — EDGE-R1: `192.168.9.6`, CORE-SW2: `192.168.9.5` |
| EDGE-R1 ↔ Router0 | `203.0.113.0/30` — EDGE-R1: `203.0.113.2`, Router0: `203.0.113.1` |

## Repository Files

All project files are kept in the same repository folder.

| File | Description |
|---|---|
| `Each_Device_Configuration.html` | Device-by-device configuration command reference. Open it in a browser to view the commands. |
| `Multi-floor_Enterprise_Network.html` | HTML version of the network topology. |
| `Multi-floor_Enterprise_Network.pdf` | PDF version of the network topology. |
| `Topology1.png` | PNG image of the network topology. |
| `Topology.svg` | SVG image of the network topology. |
| `README.md` | Project overview and documentation. |

## How to Use the Project

1. Open the network project in Cisco Packet Tracer.
2. Open `Each_Device_Configuration.html` in a web browser.
3. Find the device you want to configure and follow its command sections.
4. Configure the network devices, including VLANs and VTP, trunk links, access-port VLAN assignments, core SVIs and HSRP, DHCP, routed links, OSPF, and NAT/default routing.
5. Open the HTML or PDF topology file to inspect the network layout and compare device connections with the configuration.
6. Save the Packet Tracer project after completing the configuration.

## Network Verification

Use these commands in privileged EXEC mode on the relevant Cisco devices:

```text
show vlan brief
show interfaces trunk
show vtp status
show ip interface brief
show standby brief
show ip dhcp pool
show ip dhcp binding
show ip route
show ip ospf neighbor
show ip nat translations
show ip nat statistics
```

You can also test the network from end devices:

- Confirm that clients receive an IP address from the correct VLAN subnet.
- Ping the virtual gateway for the client's VLAN (`192.168.<VLAN-ID>.1`).
- Test communication between the required VLANs.
- Check OSPF-learned routes on the edge and core devices.
- Test connectivity to the ISP-side router.
- Generate traffic and check the NAT translations.


