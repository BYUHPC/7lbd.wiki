The main goal when creating 7lbd was to make a way for HPC users to access Windows, with the minimum amount of employee time, Windows infrastructure and expertise.  With 7lbd, the only Microsoft Windows involved is one read-only VM.  There might be thousands of copies of this VM running by thousands of different users on your cluster, but for the HPC staff, they are only maintaining one VM.  This solution has extremely low maintenance overhead, and is highly scalable, but obviously subject to Microsoft Licensing.

At the core of 7lbd is the concept of running Microsoft Windows in a highly isolated environment.  Yes, we give users access to compute on Microsoft Windows, but that is it!  These 7lbd Windows VMs run in a bubble called a network namespace with NO network connectivity to the outside world.  By design, they are completely isolated from everything.  In the articles below, we explain how these Windows VMs can be remotely accessed by users, gain access to all of a logged-in user's files and check out software licenses without having a network interface on a route-able network. Users will not have access to the Internet, printers, or any other network or Internet resource.  Only locally installed software and their files.



## Remote Desktop Connectors
[[Remote desktop connectors]] are custom daemons written for 7lbd that run as part of the Open OnDemand job.  They allow incoming connections to the Windows VM running inside the job in a completely isolated network namespace.  

## User accounts and authentication
7lbd uses a shared Windows account with a randomly assigned temporary password like most other Open OnDemand applications.  See how this is accomplished in the article, [[Windows user accounts and authentication|Windows-user-accounts-and-authentication]].

## File access

[[User File Access|User-File-Access]] is handled by a smbd daemon running as the user in the Open OnDemand job.


## VM Image Management

VMs are read-only in production and use temporary overlay files.  See [[Windows Image Management|Windows-Image-Management]] for more information.  For regular VM maintenance tasks, see the article on [[creating a maintenance OOD application for 7lbd|Creating-a-maintenance-OOD-application]].
## Windows licensing
Microsoft licensing is a highly complex topic.  It sometimes can take weeks or even months to get Microsoft licensing questions answered from your institution, from a reseller, or from Microsoft.  We HIGHLY recommend starting the licensing conversations very early in the planning and installation process.  You are looking to license Windows 11 VMs that will be used by only one remote user and that are running on a non-licensed Linux host.  This can absolutely be done, and does not require any Microsoft Server licenses, or to license any server cores.  These Windows 11 licenses may not be part of your general campus agreement, and may need to be purchased separately to augment what you already have.  There are typically options that are per VM or per named user per year.  