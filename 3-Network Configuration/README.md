# 03. Network Configuration

## Overview

Network configuration establishes communication between the virtual machines and enables OPNsense to manage traffic across the virtual network.

The lab environment uses Oracle VirtualBox networking to connect the firewall, SIEM server, and endpoint systems. NAT and Host-Only networking are configured to provide the required network connectivity and traffic isolation.

## Network Architecture

The virtual network consists of the following systems:

- OPNsense – WAN and LAN network management.
- Ubuntu – Wazuh SIEM server.
- Kali Linux – Network traffic testing.
- Windows 10 – Endpoint communication and testing.

## Network Configuration Activities

### 1. Virtual Network Adapter Configuration
Configured virtual network adapters in VirtualBox to establish connectivity between the virtual machines.

### 2. WAN Interface Configuration
Assigned and configured the WAN interface in OPNsense to provide external network connectivity through the selected VirtualBox network mode.

### 3. LAN Interface Configuration
Configured the LAN interface to establish communication with the internal virtual network.

### 4. IP Address Configuration
Assigned IP addresses to the relevant network interfaces and verified the network settings.

### 5. DHCP Configuration
Configured the DHCP service where required to provide automatic IP address allocation to connected systems.

### 6. Network Connectivity Verification
Performed connectivity tests between the virtual machines using ICMP ping requests.

## Network Testing

The following connectivity checks were performed:
![alt text](<kali ip.png>)
![alt text](<ping firewall.png>)
![alt text](<wazuh ping.png>)
![alt text](<ubuntu ping to kali.png>)
- Kali Linux to OPNsense.
- Ubuntu to OPNsense.
- Windows 10 to OPNsense.
- Communication between systems on the internal network.
- Verification of IP addresses and network interfaces.

## Outcome

The virtual network was configured to establish communication between the firewall and connected systems. Network connectivity was tested to prepare the environment for firewall policy implementation and traffic monitoring.