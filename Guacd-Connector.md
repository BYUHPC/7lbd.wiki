
# Guacamole Connector
<img align="right" src="https://github.com/user-attachments/assets/c80958e3-4266-4b68-b7e3-a0707fe18437" width="250">


## Overview

This article describes the Guacamole connector implementation for the 7lbd project. The 7lbd project offers three different connector options for accessing Windows virtual desktops, with the Guacamole connector being one of these three available methods.

The Guacamole connector provides browser-based access to Windows virtual desktops with decent lag and performance through Open OnDemand. 

## Core Components

### Client Side
Users access the Windows desktop through a standard web browser. All communication occurs over HTTPS, with 2FA authentication enforced by the Open OnDemand server. A token provided in the view.html.erb on the Open OnDemand card is also required to start the conversation.  The client's browser loads Guacamole's JavaScript client to render the Windows desktop interface and transmit user interactions.  The client JavaScript files are installed as part of the [[7lbd Guacamole build process|Build-and-test-guacamole]]. 

### Open OnDemand Server
The Open OnDemand server functions as both the authentication gateway and reverse proxy for the system. It authenticates users with 2FA, allows them to submit and manage Windows VM jobs through a web interface, and securely routes web traffic between the user's browser and compute nodes where the Windows VMs operate.

### Compute Node Environment
When a job is scheduled on a compute node, several integrated components work together:

- **Network Namespace**: An isolated network environment created by the ISO NETNS Spank Plugin for Slurm. This containment prevents the Windows VM from accessing external networks while allowing controlled internal communications.

- **Windows VM**: A QEMU-based Windows virtual machine that uses an overlay file in `/tmp` for temporary session changes. This approach preserves the base VM image while allowing user customization during their session.

- **Samba Server (SMBD)**: Provides file sharing capabilities between the user's HPC environment and the Windows VM, allowing access to data files and storage.

- **Guacamole Components**: Two key elements facilitate the remote desktop connection:
  - A Node.js server (`guacd_connector.js`) that handles WebSocket connections from the user's browser
  - The `guacd` service running in an Apptainer container that translates between the Guacamole protocol and RDP to communicate with the Windows VM

## Workflow and Data Flow

### Session Initialization
1. The user authenticates to Open OnDemand with 2FA credentials.
2. Upon submitting a Windows VM job request, Slurm schedules the job on an available compute node.
3. The ISO NETNS Spank plugin establishes an isolated network namespace with a randomly assigned communication port for Guacamole.
4. Within this namespace, the system launches the Windows VM with a temporary overlay file, starts the SMBD server for file access, and initializes the Guacamole connector and guacd apptainer container.

### Connection Establishment
When the user accesses their job through the Open OnDemand interface:
1. The browser loads Guacamole's client-side JavaScript and receives a session token.
2. A WebSocket connection is established with this session token through the Open OnDemand reverse proxy to the `guacd_connector.js` Node.js connector.  All of the Guacamole session details are contained in a separate encrypted token that the browser passes on to the connector.
3. The Guacamole connector communicates with the `guacd` container, which connects to the Windows VM via RDP.
4. The Windows desktop is rendered in the user's browser, with all interactions securely transmitted back and forth.

### Session Termination
When the job completes or times out:
1. All processes within the network namespace are terminated.
2. The temporary overlay file containing session changes is deleted.
3. Resources are released back to the compute node.

## Security Architecture

The system implements multiple security layers:
- Isolated network namespaces prevent Windows VMs from accessing external networks or other compute resources.
- Two-factor authentication protects user access.
- HTTPS encryption secures all web traffic.
- Temporary overlay files ensure VM instances start fresh for each session.
- The ISO NETNS Spank Plugin temporarily elevates privileges in the job only for essential administrative components.  Users cannot run code with elevated privileges.

## Maintenance and Administration

VM images are stored in a shared `/apps` directory for consistency across the system. Administrators can access these images in read-write mode through a dedicated "maintenance" Open OnDemand application. This separation ensures VM images cannot be modified during normal operation.

## Technologies Summary

The Guacamole connector implementation integrates several key technologies:
- **Open OnDemand**: Provides web-based access to HPC resources with authentication and job management
- **Slurm with ISO NETNS Spank Plugin**: Handles job scheduling and creates secure network isolation
- **QEMU**: Emulates the Windows virtual machine environment
- **Apache Guacamole** (customized implementation): Enables RDP over HTTPS without client software
- **Node.js**: Powers the WebSocket communication server
- **Samba**: Facilitates file sharing between the Windows VM and user storage

By using this architecture, the Guacamole connector delivers secure, browser-based Windows desktop access without requiring external network connectivity or specialized client software.

## Relationship to Other 7lbd Connectors

The Guacamole connector described in this document is one of three connector options available in the 7lbd project:

1. **Guacamole Connector**: Provides browser-based access using Apache Guacamole's protocol translation.
2. **[Connector 2]**: [Brief description of the second connector option]
3. **[Connector 3]**: [Brief description of the third connector option]

Each connector has different characteristics, requirements, and use cases. This document focuses specifically on the implementation details of the Guacamole connector option.