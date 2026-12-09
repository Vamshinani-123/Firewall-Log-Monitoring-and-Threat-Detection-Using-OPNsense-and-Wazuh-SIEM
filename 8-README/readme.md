# Firewall Log Monitoring and Threat Detection Using OPNsense and Wazuh SIEM

## 1. Project Overview

This project focuses on implementing a centralized firewall monitoring and threat detection environment by integrating OPNsense Firewall with Wazuh Security Information and Event Management (SIEM).

The environment is designed to monitor network traffic, enforce firewall security policies, collect firewall-generated logs, and analyse security events through a centralized monitoring platform.

OPNsense is deployed as the network firewall to control incoming and outgoing traffic, while Wazuh is configured to provide security event collection, analysis, and alert monitoring.

The implementation is carried out in a virtualized laboratory using Oracle VirtualBox, with multiple virtual machines representing the firewall, SIEM server, and endpoint systems.

## 2. Project Objectives

- Configure OPNsense as a network firewall.
- Establish communication between virtual machines.
- Implement firewall rules to control network traffic.
- Monitor allowed and blocked network connections.
- Analyse firewall logs and network events.
- Integrate OPNsense logs with Wazuh SIEM.
- Configure custom detection rules.
- Generate and investigate security alerts.
- Evaluate firewall monitoring and threat detection capabilities.

## 3. Technologies and Tools

| Technology | Purpose |
|---|---|
| OPNsense | Firewall and network traffic filtering |
| Wazuh SIEM | Security event monitoring and analysis |
| Ubuntu Linux | Wazuh server deployment |
| Kali Linux | Network traffic testing |
| Windows 10 | Endpoint testing |
| Oracle VirtualBox | Virtual laboratory environment |
| Syslog | Firewall log forwarding |

## 4. Lab Environment

The project uses four virtual machines with different responsibilities.

**OPNsense Firewall:** Manages network interfaces, enforces firewall rules, and records network traffic events.

**Ubuntu Linux:** Hosts Wazuh Manager, Wazuh Indexer, and Wazuh Dashboard.

**Kali Linux:** Used to generate network traffic and perform connectivity and security testing.

**Windows 10:** Used as an endpoint to test network communication and firewall policies.

## 5. Project Implementation

### Phase 1: Virtual Environment Setup
Created and configured the required virtual machines using Oracle VirtualBox. Installed the respective operating systems and prepared the laboratory infrastructure.

### Phase 2: Network Configuration
Configured NAT and Host-Only networking, assigned WAN and LAN interfaces, configured IP addresses, and verified network connectivity between virtual machines.

### Phase 3: OPNsense Firewall Configuration
Installed OPNsense, configured network interfaces, accessed the web administration dashboard, and established firewall traffic filtering policies.

### Phase 4: Firewall Traffic Testing
Generated network traffic from connected virtual machines and tested permitted and denied connections using connectivity and traffic testing methods.

### Phase 5: Firewall Log Analysis
Examined OPNsense firewall live logs to identify source and destination IP addresses, protocols, ports, firewall actions, and associated rules.

### Phase 6: Wazuh SIEM Configuration
Deployed Wazuh on Ubuntu Linux and configured its Manager, Indexer, and Dashboard components for centralized security monitoring.

### Phase 7: OPNsense and Wazuh Integration
Configured firewall log forwarding and the required log collection settings to make OPNsense events available for centralized monitoring in Wazuh.

### Phase 8: Custom Detection Rules
Configured custom Wazuh detection rules to identify selected firewall events and generate alerts based on matching event conditions.

### Phase 9: Security Alert Investigation
Examined generated security alerts, investigated event details, reviewed source and destination addresses, and compared SIEM events with firewall logs.

### Phase 10: Testing and Validation
Evaluated firewall rule enforcement, log collection, event processing, custom detection rules, and security alert generation.

## 6. Key Security Monitoring Capabilities

- Firewall traffic monitoring.
- Allowed and blocked connection analysis.
- Source and destination IP investigation.
- Network protocol and port analysis.
- Centralized firewall log collection.
- Custom security event detection.
- Wazuh alert monitoring.
- Firewall event investigation.

## 7. Expected Project Outcome

The project aims to establish an integrated firewall and SIEM monitoring environment capable of enforcing network traffic policies, collecting firewall logs, analysing security events, and generating alerts through custom Wazuh detection rules.

The implementation demonstrates practical knowledge of network security, firewall administration, log analysis, SIEM configuration, and security event investigation.

## 8. Skills Demonstrated

- Network Security
- Firewall Administration
- OPNsense Configuration
- SIEM Deployment and Configuration
- Wazuh Log Analysis
- Syslog Configuration
- Network Traffic Analysis
- Custom Detection Rules
- Security Alert Investigation
- Linux Administration
- Virtual Machine Management

## 9. Project Conclusion

This project provides practical experience in integrating firewall security with centralized security monitoring. By combining OPNsense and Wazuh SIEM, the laboratory demonstrates how firewall-generated network events can be collected, analysed, and investigated within a centralized security monitoring environment.

The project strengthens practical understanding of firewall policy enforcement, security log management, event detection, and network security investigation.

## 10. Author

**Project Domain:** Cybersecurity | Network Security | SIEM

**Tools:** OPNsense, Wazuh, Kali Linux, Ubuntu, Windows 10, Oracle VirtualBox