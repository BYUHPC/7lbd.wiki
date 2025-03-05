## Remote Desktop Connectors
### Why are connectors necessary?
One of the main security features of 7lbd is that all job processes are run in a network namespace with no external routes.  That means that all processes run in a 7lbd Open OnDemand job have a completely separate network stack set up by the ISO NETNS Spank plugin just for that job. These network stacks are 100% independent from each other with their own interfaces, routing tables,etc.  They don't share anything with the operating system's network stack running on the host.  At BYU on our 7lbd network namespaces, we do not set up ANY external routes for network traffic to get in our out of a job's network namespace.  This means there is absolutely NO way for ANY cluster or internet network traffic to talk to any of these job processes, and there is absolutely NO way for any job processes to reach out to any network or internet resource.  This means there is no email, no Internet, no DNS, no Active Directory.  Nothing.  The only possible network connectivity for 7lbd job processes is to contact other processes within the same job.  These job processes include our Windows VM, a guacd container, a samba server, and the specially designed connectors written and provided with 7lbd.  There are three provided connectors that specifically allow for remote desktop access to the Windows VM running in namespace.  These are a Guacamole Connector, a noVNC connector for admins, and a TLS proxy connector for direct RDP access.  

### How do the connectors work?
Before the network namespace is created for a job, the ISO NETNS Spank plugin opens 3 sockets and binds a port to each of these sockets.    Any time when Linux opens a file, a socket, or a pipe, the process that calls the "open" command stores a reference to the open item in what is called a file descriptor table.  The operating system associates an integer with each of these open files, sockets, or pipes.  When a process forks, the file descriptor table is inherited by the new process.  In the case of our Slurm job, the ISO NETNS Spank plugin opens a 3 sockets on our public network interface and binds an available port to each of these sockets.  The Spank plugin then finds the file descriptor numbers associated with each of these open ports.  The new network namespace is created for the job, and all of the processes started by the job inherit the file descriptor table from the Spank plugin.  The Open OnDemand job now launches the VM, along with the three remote desktop connectors.  These connector processes inherit that same file descriptor table.  Our connectors are not programmed to listen on an address and port, they are programmed to listen on a file descriptor instead.  The listeners are each assigned a specific file descriptor inside a network namespace.  Those file descriptors have access to the full outside network because they were set up outside the network namespace.  Only our connectors are programmed to listen on file descriptors.  All other software running inside the job have traditional network configurations and programming and don't know how to talk on a file descriptor.  This way we can have complete control of network traffic.  All traffic has to go through our connectors.
[[7lbd-Remote-Desktop-Connectors|7lbd-Remote-Desktop-Connectors]]

### The three connectors:


### 1. Guacamole-Based Web RDP (Browser-Based RDP)
[[Guacd Connector Architecture|Guacd-Connector]] 

**Description:**  
This solution provides a browser-based RDP (Remote Desktop Protocol) connection to Windows-based VMs. Users simply open their browser, click on the Open OnDemand job card, and view the Windows desktop—no additional software is required on their local machine. While it leverages Apache Guacamole’s underlying code, this is not a full Guacamole installation. Instead, a custom, streamlined server-side application is built and installed for this specific environment.

**Key Points:**  
- **User Setup:** No additional user-side software installation required.  
- **Server Setup:** Requires building some server-side code and installing the Open OnDemand 7lbd application.  
- **Integration:** Uses the standard Open OnDemand reverse proxy with no additional configuration changes, similar to other web-based Open OnDemand apps (e.g., JupyterLab, VSCode).  
- **Ideal Use Case:** General desktop access to Windows VMs with a zero-installation solution, without the overhead of a full Apache Guacamole deployment.
- **Performance and Features:** Performance is near the level of a dedicated RDP client.  Some features like audio may not be configured.

### 2. VNC Through noVNC (Web-Based Console Access)
[[VNC Console Connector Architecture|VNC-Console-Connector]] 

**Description:**  
VNC through noVNC provides direct access to the VM’s console, just like sitting at the VM’s own monitor. This method is particularly useful for system administrators who need to troubleshoot boot issues or interact with the VM at a low level.

**Key Points:**
- **User Setup:** No additional user-side software; accessed through a web browser.
- **Server Setup:** Requires installing the 7lbd Open OnDemand app. No modifications to Open OnDemand configuration.
- **Integration:** Uses the existing websockify and reverse proxy infrastructure, similar to other noVNC-based Open OnDemand apps (e.g., MatLab).
- **Ideal Use Case:** Troubleshooting and low-level maintenance of VMs.
- **Performance:** Noticeable mouse lag.  Not recommended for general use.

### 3. BYU TLS Proxy (FreeRDP, Remmina, MSTSC)
[[TLS-Proxy-Connector Architecture |TLS-Proxy-Connector]]

**Description:**  
This method introduces a custom proxy server that allows Remmina, FreeRDP, or MSTSC to connect directly to the VM. It provides greater flexibility and enhanced security options beyond the standard Open OnDemand reverse proxy.

**Key Points:**
- **User Setup:** Requires an RDP client like FreeRDP, Remmina or MSTSC on Microsoft Windows.  Additionally requires the installation of stunnel and a browser tunnel to manage the connections.
- **Server Setup:** Install and configure a custom proxy server on the Open OnDemand servers (outside standard Open OnDemand code).
- **Integration:** Does not alter Open OnDemand code and can tighten security for both this new RDP connection and other applications.
- **Ideal Use Case:** Enhanced security and flexible RDP access.
- **Performance and Features:** Performance and features depend on the RDP client used to connect.
- **More Information:** See [xxxx] for details on the custom proxy server and client software.






## User accounts and authentication
[[Windows user accounts and authentication|Windows-user-accounts-and-authentication]]




## File access

[[User File Access|User-File-Access]]


## VM management

[[qemu-overlay-file|qemu-overlay-file]]

## Windows licensing
Microsoft licensing is a highly complex topic.  It sometimes can take weeks or even months to get Microsoft licensing questions answered from your institution, from a reseller, or from Microsoft.  We HIGHLY recommend starting the licensing conversations very early in the planning and installation process.  You are looking to license Windows 11 VMs that will be used by only one remote user and that are running on a non-licensed Linux host.  This can absolutely be done, and does not require any Microsoft Server licenses, or to license any server cores.  These Windows 11 licenses may not be part of your general campus agreement, and may need to be purchased separately to augment what you already have.  There are typically options that are per VM or per named user per year.  

## other...
[[Guacamole-Lite-Client|Guacamole-Lite-Client]]