
<img align="right" src="https://github.com/user-attachments/assets/343c6666-e3a0-4ce4-94ab-fc391e4f1b1f" width="250">

**7lbd** ("Seven Layer Bean Dip") allows users to launch and access a Microsoft Windows desktop via [Open OnDemand](https://openondemand.org/) without requiring any additional Windows infrastructure. It treats Microsoft Windows as "just another Open OnDemand application"—similar to JupyterLab, MATLAB, or VSCode—and provides users with access to their files in a secure, isolated environment. 

## Features
- Run Windows 11 VMs on cluster nodes and make interactive sessions available through Open OnDemand.
- Utilizes [[3 different methods to deliver a desktop|Remote-Desktop-Connectors]]: web-based RDP for speed and convenience, web-based VNC console access intended for systems administrators, and direct RDP access through standard RDP clients via a custom built [[spank_oodproxy|https://github.com/BYUHPC/spank_oodproxy]] for maximum performance and utility.
- The Windows VM, desktop visualization processes, and the integrated Samba server all run in a network namespace, limiting job network traffic to job processes only.
- At the core of 7lbd is the concept of running Microsoft Windows in a highly isolated environment using the [[spank_iso_netns|https://github.com/BYUHPC/spank_iso_netns]] plugin.  Due to the [[architecture of 7lbd|Architecture]], Windows VMs have no access to the Internet, or any network resources.  There are [[some exceptions|Architecture#accessing-software-license-servers]].
- User files on the host node are available through an [[integrated Samba server|User-File-Access]].
- Uses a read-only VM with a temporary overlay file so any changes to a VM are not persistent.
- [[Authentication|Windows-user-accounts-and-authentication]] to the application is handled like most other Open OnDemand applications, through randomly assigned temporary passwords.


## Connector Demos
Short demonstrations of the user experience for each client connector
| Guacamole | VM Console | oodproxy RDP |
|---------|------------|--------------|
| [![guac_thumbnail](https://github.com/user-attachments/assets/8db90380-c61f-4678-9d78-9d26182a258a)](Guacamole%20demo) | [![vm_console_thumnail](https://github.com/user-attachments/assets/3da2d86d-5673-4733-81d2-1cf783aa8cd3)](oodproxy%20RDP%20demo)| [![oodproxy_rdp_thumnail](https://github.com/user-attachments/assets/4655cec5-00c5-4c99-99d3-07ef08336a86)](VM%20Console%20demo) |  
| [[Guacamole demo]]<br>Web-based RDP for speed and convenience | [[VM Console demo]]<br>Web-based VNC console for administrators | [[oodproxy RDP demo]]<br>Direct RDP access through a custom proxy |

## Getting Started
The [[getting started guide|Getting Started]] provides a high-level summary of the installation process, giving you an idea of what to expect to get 7lbd running without having to read through the [[Installation Guide|Installation-Guide]]. The installation process consists of many steps, and this guide offers a bird's-eye view of what to expect.

## Presentation at Global Open OnDemand Conference 2025:
- [PDF](https://drive.google.com/file/d/1IXPtU7V1fiFq6Cq7958ssWRDHm8ayApZ/view?usp=drive_link)
- Video will be linked as soon as it's posted by GOOD