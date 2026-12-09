# 04. OPNsense Firewall Configuration

## Overview

OPNsense was configured as the primary firewall within the virtual network environment. It is responsible for managing network traffic between interfaces and enforcing security policies through firewall rules.

The configuration focuses on establishing firewall interfaces, accessing the web administration interface, and implementing traffic filtering policies.

## Firewall Configuration Activities
![alt text](<opnsense ip-1.png>)

### 1. OPNsense Installation
Installed OPNsense in Oracle VirtualBox and completed the initial system configuration.

### 2. Interface Assignment
Configured the WAN and LAN interfaces to establish external and internal network connectivity.

### 3. Web GUI Configuration
Accessed the OPNsense web administration interface using its LAN IP address and verified dashboard availability.

### 4. Interface Configuration
Reviewed and configured network interface settings, including IP addressing and interface status.

### 5. Firewall Rule Management
Created firewall rules to control network communication based on traffic requirements.

### 6. Traffic Filtering
Configured rules to permit or deny selected network traffic based on source addresses, destination addresses, protocols, and ports.

### 7. Firewall Live Log Monitoring
Accessed the firewall live log interface to examine network events and verify the behaviour of configured firewall policies.

## Configuration Verification

The following checks were performed:

- Verified OPNsense dashboard accessibility.
- Checked WAN and LAN interface status.
- Reviewed configured firewall rules.
- Tested permitted network connections.
- Tested blocked network connections.
- Examined firewall live logs.

## Outcome

OPNsense was configured as the network firewall, with interface management and traffic filtering policies established. Firewall logs provide visibility into permitted and denied network connections and serve as the basis for subsequent SIEM integration.