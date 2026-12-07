# VLAN Segmentation and Inter-VLAN Routing

### Cisco Packet Tracer | Network Infrastructure Project

## Project Overview

## Network Objectives

- Design and implement a segmented network using multiple VLANs.
- Separate IT, Finance, and Server resources into distinct broadcast domains.
- Configure access ports and 802.1Q trunking.
- Implement router-on-a-stick inter-VLAN routing.
- Configure centralized DHCP services for multiple VLANs.
- Implement DHCP relay using `ip helper-address`.
- Configure internal DNS resolution.
- Verify connectivity between VLANs and network resources.
- Test dynamic IPv4 addressing and hostname resolution.

## Network Topology

<img width="965" height="557" alt="VLAN Segmentation Network-Topology" src="https://github.com/user-attachments/assets/04783760-e8c3-4529-ad2d-fa58616125b8" />


The network consists of:

- 1 Cisco 2911 Router
- 1 Cisco 2960 Layer 2 Switch
- 6 Workstations
- 1 Server

The router connects to the central switch through an 802.1Q trunk link. Router subinterfaces provide default gateway services and facilitate communication between the three VLANs.

The server is connected to a dedicated server VLAN and provides centralized DHCP and DNS services to the network.

## VLAN and IP Addressing Design

The network was divided into three VLANs to provide logical separation between departments and server resources.

| VLAN | Name | Network | Default Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | FINANCE | 192.168.20.0/24 | 192.168.20.1 |
| 30 | SERVERS | 192.168.30.0/24 | 192.168.30.1 |

### Device Allocation

- VLAN 10: PC0, PC1, PC2
- VLAN 20: PC3, PC4, PC5
- VLAN 30: Server0

### Server Configuration

Server0 was assigned a static IPv4 address:

- IPv4 Address: `192.168.30.2`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.30.1`

Department workstations receive IPv4 addresses dynamically through DHCP.

## Switch Configuration

Configured the Cisco 2960 switch to support VLAN segmentation and traffic separation.

- Created VLAN 10 for IT.
- Created VLAN 20 for Finance.
- Created VLAN 30 for Server resources.
- Assigned workstation access ports to their respective VLANs.
- Assigned the server connection to VLAN 30.
- Configured GigabitEthernet0/1 as an 802.1Q trunk.
- Enabled trunking to carry traffic for all three VLANs between the switch and router.

 ## Router Configuration

Implemented router-on-a-stick using a Cisco 2911 router to provide inter-VLAN routing.

Configured logical subinterfaces on GigabitEthernet0/0:

| Subinterface | VLAN | IP Address |
|---|---|---|
| G0/0.10 | 10 | 192.168.10.1 |
| G0/0.20 | 20 | 192.168.20.1 |
| G0/0.30 | 30 | 192.168.30.1 |

Each subinterface was configured with IEEE 802.1Q encapsulation to identify and route traffic between VLANs.

The router provides default gateway services for all three networks, allowing communication between otherwise separate VLANs.

## DHCP Configuration

Configured Server0 to provide centralized Dynamic Host Configuration Protocol (DHCP) services for the IT and Finance VLANs.

Created two DHCP address pools:

- **IT Pool:** 192.168.10.0/24
- **Finance Pool:** 192.168.20.0/24

Each DHCP pool provides clients with:
- Dynamically assigned IPv4 addresses.
- Appropriate subnet masks.
- Department-specific default gateways.
- DNS server information.

Configured DHCP relay on router subinterfaces G0/0.10 and G0/0.20 using `ip helper-address 192.168.30.2`.

This allows DHCP broadcast requests from both department VLANs to reach the centralized DHCP server located in VLAN 30.

All six workstations successfully obtained IPv4 configurations through DHCP.

## DNS Configuration

Configured the DNS service on Server0 to provide internal hostname resolution.

Created an A record:

| Hostname | IPv4 Address |
|---|---|
| server.lab.local | 192.168.30.2 |

Configured DHCP to distribute the DNS server address (192.168.30.2) to department workstations.

Verified successful hostname resolution using `nslookup` and confirmed connectivity by pinging `server.lab.local` from a workstation.

This allows network devices to access internal resources using hostnames rather than relying solely on IPv4 addresses.

## Verification and Testing

Performed connectivity and service verification to confirm proper network operation.

- Verified VLAN creation and access-port assignments using `show vlan brief`.
- Verified trunk configuration using `show interfaces trunk`.
- Confirmed router subinterfaces and IPv4 addressing using `show ip interface brief`.
- Verified DHCP address assignment on all six workstations using `ipconfig /all`.
- Confirmed DHCP server identification as 192.168.30.2.
- Tested inter-VLAN connectivity using ICMP ping.
- Verified workstation connectivity to Server0.
- Confirmed internal DNS resolution using `nslookup server.lab.local`.
- Successfully pinged the server using its hostname.

All configured VLANs, DHCP services, DNS services, and inter-VLAN connectivity tests were successful.

## Configuration Evidence

The following screenshots document the network configuration and verification process.

1. **Network Topology** – Complete Packet Tracer network diagram.
2. **VLAN Configuration** – VLAN creation and access-port assignments.
3. **Trunk Configuration** – 802.1Q trunk verification.
4. **Router Configuration** – Router subinterfaces and IP addressing.
5. **DHCP Configuration** – IT and Finance DHCP pools.
6. **DHCP Client Configuration** – Dynamic IPv4 assignments on workstations.
7. **DHCP Relay Configuration** – Router helper-address configuration.
8. **DNS Configuration** – Internal DNS A record.
9. **DNS Resolution Verification** – Successful hostname lookup.
10. **Connectivity Verification** – Successful inter-VLAN and server connectivity tests.

VLAN Config. Evidence:    

<img width="846" height="437" alt="image" src="https://github.com/user-attachments/assets/4ada0d81-7f4d-4215-88bc-ad3c19f56c61" />

Trunk Config. Evidence:

<img width="852" height="361" alt="image" src="https://github.com/user-attachments/assets/8cd4dbce-0712-4ded-858b-a7a0d1ba14d5" />

Router Config. Evidence:

<img width="870" height="306" alt="image" src="https://github.com/user-attachments/assets/9ae2f83d-6697-48c3-9d37-87c8cdc16101" />

DHCP Server Config. Evidence:

<img width="855" height="625" alt="image" src="https://github.com/user-attachments/assets/1d977451-c2fe-41c0-b74f-01da08b78edd" />

DHCP Client Config. Evidence:

<img width="852" height="441" alt="image" src="https://github.com/user-attachments/assets/e9eb23c0-0931-4ecb-bcca-c9ff6ad7bade" />

DHCP Relay Configuration Evidence:

<img width="857" height="447" alt="image" src="https://github.com/user-attachments/assets/88f00c4b-4cd2-4555-afcd-ed3ec0e218a0" />

DNS Config. Evidence:

<img width="862" height="422" alt="image" src="https://github.com/user-attachments/assets/1d4bfb3a-507c-4c2b-83d4-e13f1bddee76" />

DNS Verification Resolution Evidence:

<img width="862" height="292" alt="image" src="https://github.com/user-attachments/assets/28883cbd-991c-4350-a882-81ab119e5dac" />

Connectivity Verification Evidence:

<img width="852" height="746" alt="image" src="https://github.com/user-attachments/assets/3bf73c9c-759c-4e52-9f60-e06875aa331e" />




## Project Status

**Completed**

- Network infrastructure designed and configured.
- Three VLANs implemented for IT, Finance, and Server resources.
- 802.1Q trunking configured and verified.
- Router-on-a-stick inter-VLAN routing implemented.
- Centralized DHCP services configured and verified.
- DHCP relay configured across department VLANs.
- Internal DNS services configured and tested.
- Workstation-to-server and inter-VLAN connectivity verified.
- Supporting screenshots and technical documentation prepared.

Designed and configured a segmented enterprise-style network using Cisco Packet Tracer. The network separates IT, Finance, and Server resources into individual VLANs to establish logical network segmentation.

Implemented router-on-a-stick inter-VLAN routing, centralized DHCP services, and internal DNS resolution to provide network connectivity and automated IP address assignment across multiple departments.
