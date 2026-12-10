# ACL - Network Hardening

## Project Overview

This project demonstrates network security configuration and hardening using Cisco Packet Tracer.

The lab includes multiple network segments for IT, Finance, Servers, and Guest Wi-Fi. Security controls are implemented to restrict unauthorized access, isolate guest traffic, and reduce exposure from unused network interfaces.

**Technologies Used:**
- Cisco Packet Tracer
- VLANs
- Inter-VLAN Routing
- Extended Access Control Lists (ACLs)
- DHCP and DNS
- Switch Port Security
- Unused Interface Shutdown

- ## Network Topology

  <img width="955" height="720" alt="image" src="https://github.com/user-attachments/assets/09f5ffac-b633-47d5-a875-eb867dd892d7" />


The network consists of a central switch connected to an internal router, which provides inter-VLAN routing. The internal router connects to an ISP router for external network connectivity.

The network is divided into the following segments:

| Department / Network | VLAN | Subnet |
|---|---:|---|
| IT | 10 | 192.168.10.0/24 |
| Finance | 20 | 192.168.20.0/24 |
| Servers | 30 | 192.168.30.0/24 |
| Guest Wi-Fi | 50 | 192.168.50.0/24 |

### Network Devices
- Router0 – ISP router
- Router1 – Internal router
- Switch0 – Central switch
- Server – DHCP and DNS services
- Access Point – Guest wireless connectivity

- ## DHCP and DNS Services

A centralized server in VLAN 30 provides DHCP and DNS services to support network addressing and name resolution.

- DHCP dynamically assigns IP configuration to network clients.
- DNS provides hostname-to-IP address resolution.
- The server resides within the Server VLAN (`192.168.30.0/24`).

- ## Access Control Lists (ACLs)

An extended ACL named `Guest_Isolation` is configured to restrict traffic originating from the Guest Wi-Fi network.

The ACL is designed to prevent guest devices from accessing internal network resources, including the IT, Finance, and Server VLANs.

**Guest Network:**

- VLAN: 50
- Subnet: `192.168.50.0/24`

This security control provides network isolation between guest wireless clients and internal business resources.

## Switch Port Security

Port security is configured on switch access ports to restrict the number of MAC addresses permitted to connect.

The configuration includes:

- Sticky MAC address learning.
- Maximum of one secure MAC address per configured port.
- Violation mode set to `shutdown`.

When an unauthorized device triggers a port-security violation, the affected interface is placed into an error-disabled state.

This helps prevent unauthorized devices from connecting to protected switchports.

## Unused Interface Hardening

Unused network interfaces are administratively disabled to reduce the risk of unauthorized device connections.

**Switch0:**
- FastEthernet0/8 through FastEthernet0/24 configured with `shutdown`.
- Active endpoint connections, the trunk connection, and Guest Access Point connection remain enabled.

**Router1:**
- GigabitEthernet0/2 confirmed unused and administratively down.
- VLAN 1 interface is also administratively down.

This follows the network hardening practice of disabling unused interfaces rather than leaving them available for connection.

## Configuration Evidence

Screenshots will be included to demonstrate the network topology and security configurations implemented in Cisco Packet Tracer.

Evidence will include:

- Complete network topology.
- VLAN and network segmentation:

<img width="852" height="297" alt="image" src="https://github.com/user-attachments/assets/47ae4d06-fa89-43df-9a31-6c4d6bef330f" />

<img width="860" height="297" alt="image" src="https://github.com/user-attachments/assets/a36f66ce-1f53-4dcf-9a20-3c6493cc92bf" />


- Extended ACL configuration (`Guest_Isolation`):

<img width="862" height="247" alt="image" src="https://github.com/user-attachments/assets/5d2ef587-1720-4a16-889b-527fa7862b38" />

<img width="665" height="737" alt="image" src="https://github.com/user-attachments/assets/772f3580-2efe-4f73-8be0-bd10f37d2b61" />





  
- Switch port-security configuration:

<img width="595" height="320" alt="image" src="https://github.com/user-attachments/assets/69e88326-a767-439c-b45e-f81ac18c7bdd" />

<img width="755" height="387" alt="image" src="https://github.com/user-attachments/assets/c2e289a3-5cf3-47cb-a6b8-ee6edabed0e7" />

  
- Unused interface shutdown configuration:

  <img width="786" height="617" alt="image" src="https://github.com/user-attachments/assets/69867ef2-4618-45aa-822d-0faac41715bf" />

  <img width="836" height="260" alt="image" src="https://github.com/user-attachments/assets/dea96c4a-ba63-409a-9ebd-277fb7a4191b" />



- ## Testing and Verification

Network security controls and connectivity will be tested to verify proper operation.

Planned verification includes:
- Confirming inter-VLAN connectivity:

<img width="815" height="602" alt="image" src="https://github.com/user-attachments/assets/34635052-de43-4f87-9672-19fd37b07a33" />

<img width="577" height="635" alt="image" src="https://github.com/user-attachments/assets/e2efb4ce-d6f1-48eb-890d-b2edd7f0cfbd" />
  
- Verifying Guest Wi-Fi isolation from internal networks:

<img width="617" height="742" alt="image" src="https://github.com/user-attachments/assets/5b76b022-644d-458a-8562-ddd6f5635299" />

<img width="512" height="295" alt="image" src="https://github.com/user-attachments/assets/9bb08ba8-b1fe-4393-8f76-3ba7385e801b" />


- Confirming DHCP address assignment and DNS resolution:

<img width="700" height="380" alt="image" src="https://github.com/user-attachments/assets/18f92c33-a9c4-4821-977f-d4e22101c826" />

<img width="867" height="332" alt="image" src="https://github.com/user-attachments/assets/f64b6801-b59d-4645-96a6-6d1a4ee0c93e" />

- Verifying switch port-security operation:

<img width="742" height="367" alt="image" src="https://github.com/user-attachments/assets/d31acc70-9a95-43a9-a290-bdd919cdb685" />

<img width="707" height="435" alt="image" src="https://github.com/user-attachments/assets/9c098df9-467d-4534-a23f-db6bef40a50f" />



- Confirming unused interfaces remain administratively down.

## Skills Demonstrated

- Cisco IOS configuration and troubleshooting.
- VLAN creation and network segmentation.
- Inter-VLAN routing.
- Extended ACL implementation.
- DHCP and DNS configuration.
- Switch port security and MAC address control.
- Network interface hardening.
- Network documentation using GitHub.
