# 05. Firewall Traffic Testing

## Overview

Firewall traffic testing was performed to validate the traffic filtering policies configured in OPNsense. Network traffic was generated from connected virtual machines to examine how the firewall handles permitted and denied communication.

The testing process focused on ICMP connectivity, firewall rule enforcement, and verification of network traffic behaviour.

## Testing Activities

### 1. ICMP Connectivity Testing
Generated ICMP echo requests using ping commands to verify communication between virtual machines and network interfaces.

### 2. Allowed Traffic Testing
Tested network communication permitted by the configured firewall rules and verified successful connectivity.

### 3. Blocked Traffic Testing
Generated network traffic matching configured block rules to verify that OPNsense denies the selected connections.

### 4. Firewall Rule Verification
Examined the configured firewall policies to confirm that traffic was processed according to the applicable rules.

### 5. Live Traffic Monitoring
Monitored network events through the OPNsense firewall live log interface during traffic testing.

### 6. Traffic Behaviour Analysis
Compared the results of permitted and denied connections to evaluate firewall policy enforcement.

## Testing Results
![alt text](<Screenshot 2026-12-04 152620.png>)
![alt text](<Screenshot 2026-12-04 184434.png>)
![alt text](<Screenshot 2026-12-04 152605.png>)

![alt text](<Screenshot 2026-12-04 142630.png>)
The traffic testing process was used to verify:

- Network connectivity between virtual machines.
- Successful communication for permitted traffic.
- Rejection of traffic matching configured block rules.
- Visibility of firewall events in live logs.
- Correct operation of firewall filtering policies.

## Outcome

Firewall traffic testing demonstrated the operation of configured OPNsense filtering policies. The observed connection results and corresponding firewall logs provide evidence for evaluating network access control and preparing for detailed firewall log analysis.