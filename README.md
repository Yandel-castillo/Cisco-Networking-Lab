# Cisco-Networking-Lab
## Overview

This project demonstrates fundamental Cisco networking concepts using Cisco Packet Tracer. The objective was to configure Cisco networking devices, assign IPv4 addresses, verify connectivity, and document the configuration process.

This lab simulates tasks commonly performed by Network Support Technicians, Help Desk Technicians, and Junior Network Administrators in an enterprise environment.


## Objectives
* Configure Cisco networking devices
* Assign IPv4 addressing
* Configure required network services or routing
* Verify network connectivity
* Troubleshoot interface and connectivity issues
* Practice Cisco IOS command-line configuration
* Document findings in a professional format


  ## Environment
* Platform: Cisco Packet Tracer
* Operating System: Windows 11
  * Devices Used:
  * Cisco Routers
  * Cisco Switches
  * PCs
* Connection Type: Ethernet


# Network Topology
## Original Topology
The lab began with an empty Packet Tracer workspace. Cisco routers, switches, and end devices were added according to the lab instructions before any physical connections or configurations were made.

## Screenshot
<img width="1920" height="1020" alt="Screenshot 2026-06-20 141533" src="https://github.com/user-attachments/assets/280cbc5c-3338-4bbd-a047-c945d30eb197" />
Figure 1: Initial Packet Tracer workspace before network connections were established.


## Connected Topology
After placing the devices, Ethernet cables were used to connect the routers, switches, and end devices according to the provided network diagram.

At this stage, no device configuration had been performed.
During the initial configuration, one of the network links displayed an orange status, indicating that the interface had not yet reached an operational state.

Rather than continuing with the configuration, the issue was investigated to ensure the network was functioning correctly.

## Screenshot
<img width="1576" height="866" alt="Screenshot 2026-06-20 142435" src="https://github.com/user-attachments/assets/0defae60-21f7-4994-abe4-e8fb0c234758" />
Figure 2: Connected Topology showing the interface in a orange state.



# Troubleshooting
The following troubleshooting steps were performed:

* Verified the correct cable type was used.
* Confirmed devices were connected to the correct interfaces.
* Verified interface configuration.
* Checked interface status.
* Enabled the interface (if required) using:
  ## command:
  no shutdown

* Allowed Packet Tracer time to complete interface initialization.

  ## Result
  After verifying the configuration and allowing the interface to initialize, the connection transitioned from orange to green, indicating that the link was fully operational.

  # Final Topology
  Once the issue was resolved, all network connections displayed a green status and the topology was ready for configuration verification.

  ## Screenshot
<img width="1920" height="1020" alt="Screenshot 2026-06-20 142709" src="https://github.com/user-attachments/assets/e8cab19b-2a13-4bcd-8a2d-0251b8bb5482" />
Figure 2: Final Packet Tracer topology after troubleshooting.


# Configuration Steps
The required network configuration was completed according to the lab instructions.

## Examples include:

Assigning IP addresses
* Configuring router or switch interfaces
* Configuring routing
* Configuring other required network services

## Result
The required configuration was successfully applied to the network devices.

<img width="877" height="888" alt="Screenshot 2026-06-20 144028" src="https://github.com/user-attachments/assets/039c9e84-d0cc-4b39-b6f5-67e160647611" />


# 2. Verify Network Connectivity 
The completed configuration was verified using Cisco Packet Tracer and Cisco IOS verification commands.

Examples include:

* show ip interface brief
* show running-config
* ping

## Result
Verification confirmed that the configured devices communicated successfully and the network operated as expected.

<img width="877" height="888" alt="Screenshot 2026-06-20 181748" src="https://github.com/user-attachments/assets/1496e718-e225-40ca-9f2b-85e38deb89fe" />

# Skills Demonstrated
* Cisco Packet Tracer
* Cisco IOS Command Line Interface (CLI)
* Network Device Configuration
* IPv4 Addressing
* Network Troubleshooting
* Connectivity Testing
* Network Verification
* Technical Documentation

# Key Takeaway
This lab demonstrates a structured approach to deploying and troubleshooting a Cisco network:

1. Build the network topology.
2. Connect networking devices.
3. Verify physical connectivity.
4. Troubleshoot interface issues.
5. Configure the required network settings.
6. Verify successful communication.
7. Document the completed deployment.

Following this workflow reinforces networking fundamentals and reflects common procedures used by IT support and networking professionals.

# Conclusion
This lab successfully demonstrated the deployment of a basic Cisco network using Cisco Packet Tracer. Beginning with an empty workspace, networking devices were added, connected, configured, and verified. During the deployment process, an interface initially remained in an orange state, requiring troubleshooting before full connectivity could be established. After resolving the issue, all network connections became operational, and successful communication between devices was verified.

Completing this project strengthened my understanding of network deployment, device connectivity, troubleshooting methodology, and technical documentation while reinforcing practical skills applicable to entry-level IT support and networking roles.

# Author
Yandel Castillo

Aspiring IT Support / Help Desk Professional

GitHub Portfolio Project
