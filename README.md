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
## Initial Topology
The network topology was assembled according to the lab instructions. During the initial configuration, one of the network links displayed an orange status, indicating the interface had not yet reached an operational state. Before continuing with the lab, the issue was investigated and corrected.

## Result
The orange interface indicated that additional configuration or initialization was required before full network connectivity could be established.

(Image Here failed topology)

Figure 1: Initial Packet Tracer topology showing the interface in an orange state.

# Troubleshooting
To identify the issue, the following checks were performed:
* Verified the correct cable type was used.
* Confirmed the proper interfaces were connected.
* Verified interface configuration.
* Checked interface status.
* Enabled the interface (if required) using:

  ## command:
  no shutdown

  ## Result
  After verifying the configuration and allowing the interface to initialize, the connection transitioned from orange to green, indicating that the link was fully operational.

  # Final Topology
  Once the issue was resolved, all network connections displayed a green status and the topology was ready for configuration verification.

  ## Screenshot

(Image here)

Figure 2: Final Packet Tracer topology after troubleshooting.


  
