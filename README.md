# Enterprise Networking Lab (Cisco Packet Tracer)

## Overview

This project demonstrates the design, implementation, and troubleshooting of a small enterprise network using Cisco Packet Tracer. The network was built to simulate a real-world business environment by implementing network segmentation with VLANs, inter-VLAN routing, DHCP, DNS, FTP, HTTP services, and wireless connectivity.

The goal of this lab was to strengthen my understanding of enterprise networking concepts while gaining hands-on experience configuring Cisco networking devices and troubleshooting connectivity issues.

---

## Objectives

* Design a small enterprise network
* Configure VLANs for network segmentation
* Implement Router-on-a-Stick for inter-VLAN routing
* Configure DHCP for automatic IP addressing
* Configure a server with a static IP address
* Enable DNS, HTTP, and FTP services
* Configure a wireless access point for guest devices
* Verify end-to-end connectivity
* Practice troubleshooting using Cisco IOS commands

---

## Technologies Used

* Cisco Packet Tracer
* Cisco Router
* Cisco Catalyst 2960 Switch
* Windows Server
* Desktop PCs
* Wireless Access Point
* Cisco IOS CLI

---

## Network Topology

The network consists of:

* Internet Cloud
* Cisco Router
* Cisco 2960 Switch
* File/DNS/Web/FTP Server
* Three Employee Workstations
* Wireless Access Point
* Guest Laptop

*A full network topology diagram is included in the screenshots folder.*

---

## IP Addressing Scheme

| VLAN    | Purpose        | Network         | Default Gateway |
| ------- | -------------- | --------------- | --------------- |
| VLAN 10 | Employees      | 192.168.10.0/24 | 192.168.10.1    |
| VLAN 20 | Servers        | 192.168.20.0/24 | 192.168.20.1    |
| VLAN 30 | Guest Wireless | 192.168.30.0/24 | 192.168.30.1    |
| VLAN 40 | Management     | 192.168.40.0/24 | 192.168.40.1    |

### Server

* Static IP Address: 192.168.20.2
* DNS Server: 192.168.20.2
* Default Gateway: 192.168.20.1

---

## VLAN Configuration

Configured four VLANs to separate network traffic and improve security.

* VLAN 10 – Employee Devices
* VLAN 20 – Server Network
* VLAN 30 – Guest Wireless
* VLAN 40 – Network Management

Each switch port was assigned to the appropriate VLAN, and the router-facing interface was configured as a trunk port to carry traffic for multiple VLANs.

---

## Router Configuration

The router was configured using Router-on-a-Stick by creating IEEE 802.1Q subinterfaces for each VLAN.

Configured subinterfaces:

* GigabitEthernet0/1.10
* GigabitEthernet0/1.20
* GigabitEthernet0/1.30
* GigabitEthernet0/1.40

Each subinterface was assigned the default gateway for its respective VLAN.

---

## DHCP Configuration

The router provides DHCP services for client devices.

DHCP pools were created for:

* Employee Network
* Guest Wireless Network

The server uses a manually assigned static IP address to ensure network services remain available at a consistent address.

---

## Server Configuration

The server was configured with:

* Static IP Address
* DNS Service
* HTTP Service
* FTP Service

These services provide basic enterprise network functionality and allow client devices to test DNS resolution and web/FTP connectivity.

---

## Wireless Configuration

A wireless access point was configured to provide guest wireless connectivity.

The guest laptop successfully obtained an IP address through DHCP and communicated with the guest network gateway.

---

## Verification and Testing

The following tests were successfully completed:

* VLAN verification
* Trunk verification
* Router interface verification
* DHCP lease verification
* Client IP assignment
* Successful ping tests between devices
* Wireless client connectivity
* HTTP server access
* DNS functionality

Cisco verification commands used include:

```text
show vlan brief
show interfaces trunk
show ip interface brief
show ip dhcp pool
show ip dhcp binding
show running-config
```

---

## Troubleshooting

One of the primary issues encountered during this lab involved the wireless guest network.

### Issue

The wireless laptop repeatedly received an IP address of:

```text
0.0.0.0
```

indicating that DHCP requests were not being fulfilled.

### Troubleshooting Process

* Verified router interfaces
* Verified DHCP pools
* Verified router subinterfaces
* Checked trunk configuration
* Tested with static addressing
* Reviewed VLAN assignments
* Verified physical cabling

### Root Cause

The wireless access point was connected to a different switch port than the one originally configured for the Guest VLAN.

Because of the incorrect VLAN assignment, DHCP broadcasts from the wireless client never reached the router.

### Resolution

The switch port connected to the access point was assigned to the correct Guest VLAN.

After correcting the VLAN assignment:

* DHCP leases were issued successfully.
* The wireless laptop obtained an IP address.
* Connectivity was fully restored.

This reinforced the importance of verifying both physical connections and Layer 2 configuration before assuming higher-layer services are at fault.

---

## Skills Demonstrated

* Cisco IOS Configuration
* VLAN Implementation
* Router-on-a-Stick
* DHCP Configuration
* Static IP Addressing
* DNS Services
* HTTP Services
* FTP Services
* Wireless Networking
* Enterprise Network Design
* Network Documentation
* Layer 2 Troubleshooting
* Layer 3 Troubleshooting
* Connectivity Verification

---

## Lessons Learned

This project strengthened my understanding of enterprise networking by demonstrating how multiple networking technologies work together to provide secure and reliable communication.

The lab also emphasized the importance of systematic troubleshooting. A single incorrect switch port assignment prevented DHCP from functioning correctly, reinforcing that many network issues originate at the physical or data-link layers rather than the application layer.

---

## Future Improvements

Future enhancements to this lab include:

* Implement Access Control Lists (ACLs)
* Configure SSH for secure device management
* Implement Port Security
* Configure NAT/PAT
* Add OSPF routing
* Add additional switches and VLANs
* Expand the network into a multi-site environment

---

## Screenshots

Project screenshots are located in the **screenshots** folder and include:

* Network Topology
* VLAN Configuration
* Trunk Configuration
* Router Interfaces
* DHCP Configuration
* Server Configuration
* Wireless Configuration
* Connectivity Testing
* HTTP Server Test

---

## Author

**Jeremy Banks**

This project is part of my ongoing IT Home Lab portfolio, where I build hands-on projects to develop practical skills in networking, systems administration, and cybersecurity.
