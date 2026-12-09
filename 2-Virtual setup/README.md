# 02. Virtual Environment Setup

## Overview

The virtual environment was established using Oracle VirtualBox to create an isolated laboratory for firewall configuration, network traffic testing, and security event monitoring.

Multiple virtual machines were deployed to simulate a small network infrastructure in which OPNsense functions as the firewall, Ubuntu hosts the Wazuh SIEM platform, and Kali Linux and Windows 10 act as testing endpoints.

## Virtual Machine Configuration

### 1. OPNsense Firewall
Purpose: Provides network traffic filtering, firewall policy enforcement, and network monitoring.

### 2. Ubuntu Linux
Purpose: Hosts the Wazuh SIEM components, including the Manager, Indexer, and Dashboard.

### 3. Kali Linux
Purpose: Serves as a testing machine for generating network traffic and performing connectivity and security tests.

### 4. Windows 10
Purpose: Acts as an endpoint system for network communication and firewall testing.
![alt text](image.png)


## Implementation Steps

- Installed Oracle VirtualBox.
- Created virtual machines for OPNsense, Ubuntu, Kali Linux, and Windows 10.
- Installed the respective operating systems.
- Allocated system resources to each virtual machine.
- Configured virtual network adapters.
- Verified that all virtual machines booted successfully.
- Prepared the virtual machines for network configuration and firewall integration.

## Outcome

The virtual laboratory environment was prepared with separate virtual machines for firewall management, SIEM monitoring, and endpoint testing. This environment provides the infrastructure required for the subsequent network configuration and security monitoring stages.