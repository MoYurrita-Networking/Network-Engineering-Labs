# Small Office Network Deployment
### Cisco Packet Tracer | Network Infrastructure Project

## Project Overview

Designed and configured a small office network using Cisco Packet Tracer. The network connects workstations, a server, and a network printer through a central switch and router.

## Network Objectives

- Design a functional small office LAN.
- Configure IPv4 addressing.
- Establish DHCP services for client devices.
- Configure a default gateway.
- Verify connectivity between network devices.
- Troubleshoot network communication issues.

## Network Topology

<img width="988" height="532" alt="Small Office Network Deployment" src="https://github.com/user-attachments/assets/5ce6c701-e381-4913-84d2-b9f7cb68dba6" />


## Network Configuration

| Device | IPv4 Address | Purpose |
|---|---|---|
| Router0 | 192.168.10.1 | Default gateway |
| Server0 | 192.168.10.2 | DHCP and DNS |
| PC0 | DHCP assigned | Workstation |
| PC1 | DHCP assigned | Workstation |
| PC2 | DHCP assigned | Workstation |
| Printer0 | 192.168.10.8 | Network printer |

**Network:** 192.168.10.0/24

**Subnet Mask:** 255.255.255.0

## Technologies Demonstrated

- IPv4 addressing and subnetting
- DHCP configuration
- DNS configuration
- Default gateway configuration
- LAN connectivity
- Network troubleshooting

## Verification and Testing

Connectivity was tested using ICMP ping commands between network devices.

| **Test** | **Result** |
|---|---|
| DHCP Address Assignment (PC0, PC1, PC2) | Successful |
| Default Gateway Assignment | Successful |
| PC-to-Router Connectivity | Successful |
| PC-to-Server Connectivity | Successful |
| PC-to-Printer Connectivity | Successful |
| Workstation-to-Workstation Connectivity | Successful |
| Internal DNS Resolution | Successful |

### DNS Verification

| **Setting** | **Value** |
|---|---|
| DNS Server | 192.168.10.2 |
| Internal Hostname | server.office.local |
| Resolved IPv4 Address | 192.168.10.2 |
| DNS Resolution | Successful |

## Tools Used

- Cisco Packet Tracer
- Cisco IOS
- GitHub

## Project Status

Core network deployment and testing completed.

- Network infrastructure configured.
- DHCP and DNS services operational.
- Workstation connectivity verified.
- Internal DNS resolution verified.
- Supporting screenshots and documentation finalized.

## Configuration Evidence

### DHCP Configuration

<img width="1755" height="597" alt="image" src="https://github.com/user-attachments/assets/5b66836e-d5d5-4a0c-93fb-9747e0c8c723" />

### DHCP Client Configuration

<img width="862" height="772" alt="image" src="https://github.com/user-attachments/assets/3043a62b-e0c2-4076-828f-70e46cac1c28" />


### DNS Configuration

<img width="1702" height="312" alt="image" src="https://github.com/user-attachments/assets/f13d84c8-9384-4046-9cd9-712e9a061a33" />

### DNS Resolution Verification

<img width="880" height="387" alt="image" src="https://github.com/user-attachments/assets/3e21a731-f97e-483b-945a-d76b34a401c7" />

### Connectivity Verification

<img width="875" height="672" alt="image" src="https://github.com/user-attachments/assets/c8e657ed-1541-4fc9-8213-f59ea8e6c108" />

### Printer Static Config

<img width="870" height="345" alt="Printer static config" src="https://github.com/user-attachments/assets/550b63db-4f3e-4b7b-8c88-9ede1743c804" />

<img width="852" height="350" alt="image" src="https://github.com/user-attachments/assets/57d076f6-a301-4508-a796-9834e392c8cc" />



