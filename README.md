# 🌐 Cisco Packet Tracer – Enterprise Network Design and Topology Creation



## 📌 Project Overview

This project focuses on designing, configuring, and simulating three different enterprise-level network topologies using **Cisco Packet Tracer**.

The project demonstrates practical networking concepts, including network architecture, IPv4 addressing, subnetting, VLAN segmentation, inter-VLAN routing, static routing, DHCP configuration, and end-to-end connectivity verification.

Three different network environments are designed:

1. Campus LAN Network
2. Branch Office Network
3. Multi-Layer Enterprise Network

Each topology is designed to contain at least **30 network nodes**, including routers, switches, PCs, servers, and other end devices.

## 🎯 Project Objectives

- Design three unique enterprise network topologies.
- Create logical and hierarchical network architectures.
- Configure Cisco routers and switches.
- Implement IPv4 addressing and subnetting.
- Configure VLANs and inter-VLAN routing.
- Implement static routing between different networks.
- Configure DHCP services.
- Establish communication between multiple network segments.
- Verify connectivity using ping and traceroute.
- Document configurations, addressing schemes, and simulation results.

---

# 🏢 LAB 1 – CAMPUS LAN NETWORK

## 1.1 Overview

The Campus LAN design represents a university or educational institution with multiple departments connected through a centralized network infrastructure.

The network uses VLAN segmentation to separate departments and inter-VLAN routing to enable communication between different departments.

## 1.2 Network Architecture

**Proposed network components:**

| Device      | Quantity |
| ----------- | -------: |
| Routers     |        3 |
| Switches    |        6 |
| PCs         |       20 |
| Servers     |        1 |
| Total Nodes |       30 |

## 1.3 Network Topology Diagram

```mermaid
flowchart TB
    R1["Router 1 - Core"]
    R2["Router 2"]
    R3["Router 3"]

    R1 --- R2
    R1 --- R3

    R1 --- S1["Switch 1"]
    R2 --- S2["Switch 2"]
    R2 --- S3["Switch 3"]
    R3 --- S4["Switch 4"]
    R3 --- S5["Switch 5"]
    R1 --- S6["Switch 6"]

    S1 --- V1["VLAN 10 - Admin"]
    S2 --- V2["VLAN 20 - Faculty"]
    S3 --- V3["VLAN 30 - Students"]
    S4 --- V4["VLAN 40 - Laboratory"]
    S5 --- V5["VLAN 50 - Library"]
    S6 --- V6["VLAN 60 - Servers"]

    V1 --- P1["End Devices"]
    V2 --- P2["End Devices"]
    V3 --- P3["End Devices"]
    V4 --- P4["End Devices"]
    V5 --- P5["End Devices"]
    V6 --- P6["Server"]
```

*Note: Illustrative architecture. Actual device connections and VLAN configurations will be documented using Packet Tracer screenshots.*

## 1.4 Implementation

- Create a campus network using three routers and six switches.
- Connect departmental networks.
- Configure VLANs for different departments.
- Assign switch ports to appropriate VLANs.
- Configure inter-VLAN routing.
- Assign IPv4 addresses to network devices.
- Verify communication between different VLANs.

## 1.5 VLAN Planning

| VLAN ID | Department     |
| ------- | -------------- |
| VLAN 10 | Administration |
| VLAN 20 | Faculty        |
| VLAN 30 | Students       |
| VLAN 40 | Laboratory     |
| VLAN 50 | Library        |
| VLAN 60 | Servers        |

## 1.6 Expected Outcome

A segmented campus network that provides organized communication between departments while maintaining logical separation through VLANs.

---

# 🌍 LAB 2 – BRANCH OFFICE NETWORK

## 2.1 Overview

The Branch Office Network represents an enterprise organization with a central headquarters connected to multiple remote branch offices.

Routers are used to connect different branch networks, while static routing enables communication between remote locations.

## 2.2 Network Architecture

**Proposed network components:**

| Device         | Quantity |
| -------------- | -------: |
| Main Router    |        1 |
| Branch Routers |        2 |
| Switches       |        6 |
| Workstations   |       20 |
| Servers        |        1 |
| Total Nodes    |       30 |

## 2.3 Network Topology Diagram

```mermaid
flowchart TB
    HQ["Headquarters"]
    R1["Main Router"]

    HQ --- R1

    R1 --- R2["Branch Router 1"]
    R1 --- R3["Branch Router 2"]

    R1 --- S1["HQ Switch 1"]
    R1 --- S2["HQ Switch 2"]

    R2 --- S3["Branch 1 Switch 1"]
    R2 --- S4["Branch 1 Switch 2"]

    R3 --- S5["Branch 2 Switch 1"]
    R3 --- S6["Branch 2 Switch 2"]

    S1 --- H1["HQ Workstations"]
    S2 --- H2["HQ Server"]

    S3 --- B1["Branch 1 Workstations"]
    S4 --- B2["Branch 1 Workstations"]

    S5 --- C1["Branch 2 Workstations"]
    S6 --- C2["Branch 2 Workstations"]
```

*Note: Illustrative architecture showing the logical relationship between headquarters and branch offices.*

## 2.4 Implementation

- Create a central headquarters network.
- Connect two remote branch networks.
- Configure routers for each location.
- Assign separate IPv4 subnets to each branch.
- Configure static routing.
- Establish connectivity between headquarters and branches.
- Verify end-to-end communication.

## 2.5 Routing Implementation

Static routes will be configured to allow communication between the headquarters and remote branch networks.

Example Cisco IOS command:

```bash
ip route <destination-network> <subnet-mask> <next-hop-ip>
```

The actual destination networks and next-hop addresses will depend on the final addressing plan.

## 2.6 Expected Outcome

A distributed enterprise network that enables communication and resource sharing between headquarters and remote branch offices.

---

# 🏬 LAB 3 – MULTI-LAYER ENTERPRISE NETWORK

## 3.1 Overview

The Multi-Layer Enterprise Network represents a large organization using a hierarchical network architecture.

The design integrates multiple routers, switches, DHCP services, and a centralized server farm to support enterprise network operations.

## 3.2 Network Architecture

**Proposed network components:**

| Device              | Quantity |
| ------------------- | -------: |
| Routers             |        3 |
| Switches            |        8 |
| PCs and End Devices |       18 |
| Servers             |        1 |
| Total Nodes         |       30 |

## 3.3 Network Topology Diagram

```mermaid
flowchart TB
    R1["Core Router"]
    R2["Distribution Router 1"]
    R3["Distribution Router 2"]

    R1 --- R2
    R1 --- R3

    R1 --- S1["Core Switch"]

    R2 --- S2["Distribution Switch 1"]
    R2 --- S3["Distribution Switch 2"]

    R3 --- S4["Distribution Switch 3"]

    S2 --- S5["Access Switch 1"]
    S2 --- S6["Access Switch 2"]

    S3 --- S7["Access Switch 3"]
    S4 --- S8["Access Switch 4"]

    S1 --- SV["Central Server Farm"]
    SV --- DHCP["DHCP Server"]

    S5 --- D1["Department A Devices"]
    S6 --- D2["Department B Devices"]
    S7 --- D3["Department C Devices"]
    S8 --- D4["Department D Devices"]
```

*Note: Illustrative hierarchical architecture. Actual routing, switching, and DHCP configurations will be included after implementation.*

## 3.4 Implementation

- Design a hierarchical enterprise network.
- Configure three or more routers.
- Connect eight or more switches.
- Establish core, distribution, and access layers.
- Configure DHCP services.
- Create a centralized server farm.
- Assign IP addresses to network segments.
- Configure routing and connectivity.
- Verify communication between departments.

## 3.5 DHCP Configuration

DHCP will be implemented to automatically assign IP addresses to end devices.

Example Cisco IOS configuration:

```bash
ip dhcp pool ENTERPRISE
network <network-address> <subnet-mask>
default-router <gateway-address>
dns-server <dns-server-address>
```

The actual addressing values will be specified in the final configuration.

## 3.6 Expected Outcome

A hierarchical enterprise network that supports centralized services, dynamic IP allocation, and communication between multiple departments.

---

# 🛠️ TECHNOLOGIES AND TOOLS

| Technology          | Purpose                               |
| ------------------- | ------------------------------------- |
| Cisco Packet Tracer | Network design and simulation         |
| Cisco IOS CLI       | Device configuration                  |
| IPv4                | Network addressing                    |
| Subnetting          | Network segmentation                  |
| VLAN                | Logical network separation            |
| Inter-VLAN Routing  | Communication between VLANs           |
| Static Routing      | Communication between remote networks |
| DHCP                | Automatic IP allocation               |
| ICMP                | Connectivity testing                  |
| Ping                | Network verification                  |
| Traceroute          | Network path analysis                 |

# 🌐 NETWORKING CONCEPTS APPLIED

The project covers the following networking concepts:

1. LAN and WAN Architecture
2. Network Topologies
3. OSI Reference Model
4. TCP/IP Model
5. Ethernet Communication
6. IPv4 Addressing
7. Subnetting
8. VLAN Configuration
9. Inter-VLAN Routing
10. Static Routing
11. DHCP Configuration
12. Network Security Fundamentals
13. Network Troubleshooting

# 💻 CISCO IOS CONFIGURATION COMMANDS

## Router Commands

```bash
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
ip address <ip-address> <subnet-mask>
no shutdown
exit
show ip interface brief
show ip route
show running-config
```

## Switch Commands

```bash
enable
configure terminal
hostname S1
vlan 10
name ADMIN
exit
show vlan brief
show interfaces status
show running-config
```

## VLAN and Trunk Configuration

```bash
interface gigabitEthernet 0/1
switchport mode trunk
no shutdown
```

## Connectivity Testing

```bash
ping <destination-ip>
tracert <destination-ip>
```

*Note: Commands are configuration examples. Interface names and configuration details may vary depending on the selected Packet Tracer devices.*

# 🧪 NETWORK VERIFICATION

Each topology will be tested to verify correct network operation.

| Test                | Verification                               |
| ------------------- | ------------------------------------------ |
| Router Interfaces   | `show ip interface brief`                  |
| Routing Table       | `show ip route`                            |
| VLAN Configuration  | `show vlan brief`                          |
| Device Connectivity | `ping`                                     |
| Network Path        | `tracert`                                  |
| DHCP Allocation     | Verify automatically assigned IP addresses |

The results will be documented with actual Packet Tracer screenshots.

# 📊 IP ADDRESSING AND SUBNETTING

Each laboratory will have a separate IPv4 addressing plan.

The addressing tables will contain:

- Network ID
- Subnet Mask
- Default Gateway
- Device IP Address
- VLAN ID
- Network Segment

Refer to the individual lab folders for the completed addressing tables.

# 📸 PROJECT SCREENSHOTS

# 1. <img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/2d75cbe5-24bb-4054-b11d-e56438a49270" />
# 2.<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9ff79e6e-09dc-4b7c-aa90-a93004fab4e8" />
# 3.<img width="1726" height="1135" alt="image" src="https://github.com/user-attachments/assets/23a99665-e34f-437e-9b09-3998de3285e4" />
# 4.<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/4f95b9d1-b39e-417f-9778-66c55eae7375" />





# 🎓 LEARNING OUTCOMES

Through this project, I aim to develop practical experience in:

- Designing enterprise-level network architectures.
- Configuring Cisco routers and switches.
- Implementing VLANs and inter-VLAN routing.
- Planning IPv4 addressing and subnetting schemes.
- Configuring static routing.
- Implementing DHCP services.
- Understanding hierarchical network architecture.
- Establishing communication between remote networks.
- Troubleshooting network connectivity issues.
- Documenting and evaluating network implementations.



# 🔗 REFERENCES

- [Cisco Networking Academy](https://www.netacad.com/)
- [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)
- [Cisco Official Website](https://www.cisco.com/)

# 👩‍💻 AUTHOR

**Dejashini T. P.**

Electronics and Communication Engineering

GitHub: [@Dejashini123](https://github.com/Dejashini123)

---

\<p align="center">
&#x20; \<b>Designed and documented as part of Cisco Networking Practical Learning.\</b>
\</p>

⭐ If you find this project useful, feel free to explore the repository and its network design implementations.
