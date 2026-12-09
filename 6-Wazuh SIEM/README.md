# 07. Wazuh SIEM Configuration

## Overview

Wazuh was deployed as the centralized Security Information and Event Management (SIEM) platform for security event collection, analysis, and monitoring within the virtual laboratory.

The Wazuh server was installed on Ubuntu Linux. Its core components were configured to provide security event processing, indexed data storage, and centralized monitoring through a web-based dashboard.

## Wazuh Architecture

![alt text](<ubuntu start ,status dashboard.png>)
![alt text](<ubuntu manager start,status.png>)
![alt text](<ubuntu start,status indexer.png>)
### 1. Wazuh Manager
Responsible for receiving and analysing security events, applying detection rules, and generating security alerts.

### 2. Wazuh Indexer
Responsible for storing and indexing security event data to support searching, filtering, and investigation.

### 3. Wazuh Dashboard
Provides a graphical interface for monitoring security events, reviewing alerts, and investigating detected activities.

## Configuration Activities

### 1. Ubuntu Server Preparation
Prepared the Ubuntu virtual machine for Wazuh deployment and verified system connectivity.

### 2. Wazuh Installation
Installed the Wazuh platform and configured its required components.

### 3. Manager Configuration
Verified the Wazuh Manager service and its event analysis functionality.

### 4. Indexer Configuration
Verified the Wazuh Indexer service responsible for storing and indexing security data.

### 5. Dashboard Configuration
Accessed the Wazuh Dashboard and reviewed its monitoring and security event interfaces.

### 6. Service Verification
Checked the status of the Wazuh components to confirm that the services were running correctly.

### 7. Security Event Monitoring
Accessed the dashboard to review available security events, alerts, and monitoring information.

## Outcome

The Wazuh SIEM environment was deployed on Ubuntu Linux with its Manager, Indexer, and Dashboard components. The platform provides the centralized monitoring infrastructure required for subsequent firewall log integration and security alert investigation.