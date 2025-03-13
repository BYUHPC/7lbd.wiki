7lbd has a large number of moving parts.  This installation guide will help break down this process. See the [[prerequisite list|Prerequisites]] for prerequisites for each section of the install.


## Build and test a Windows VM
The following instructions will assist with building a VM and get it running on your cluster.  In these initial steps will not use Slurm to run jobs. We are also not going to be overly concerned about the security of the setup.  We are first making sure things are installed and running properly before adding very strict layers of security.
The following apply to this initial proof of concept build:
- There will be no network namespace
- The Windows VM will be on your local network
- The Windows VM will use whatever accounts and passwords created when building the VM
- The guacd container will also be accessible on your network
- Samba will not be available
### Build a Windows VM
Instructions to [[build a Windows VM|Create-a-Windows-VM-image]] with all of the necessary drivers and OOD integration.  This most likely cannot be done on your cluster.
### Boot the Windows VM on your cluster
Customize a pre-made script to [[get a Windows VM to boot on your cluster|Boot Windows VM on cluster]].  This will not be in a Slurm job yet.
### Build and test Guacamole
Use pre-made scripts to [[build the Guacamole client and server code | Build and test Guacamole]] and test for RDP connectivity to VM.  This will also not be in a Slurm job.

## Get Windows jobs running in Open OnDemand
The following instructions will assist with getting your VM running in a Open OnDemand job in a secure, network namespace with file access.

The following should apply if these steps are completed correctly:
- All job processes will run in a network namespace
- The Windows VM will only be accessible through 7lbd connectors
- The Windows VM change the shared user account password at boot
- The guacd container will be isolated in the network namespace
- Samba will be accessible from the VM in the network namespace

### Install spank_iso_netns Plugin
Install, configure, and test the [[spank_iso_netns|https://github.com/BYUHPC/spank_iso_netns]] plugin to create a network namespace for Slurm jobs.  Use this [[installation article|Install spank iso netns for 7lbd]] to install and test spank_iso_netns for use with 7lbd.

### Install 7lbd to Open OnDemand
[[Installing the 7lbd Open OnDemand application| 7lbd OOD Install]] is similar to most other OOD applications; copy the files to the web server and customize the scripts to your HPC center.  The above instructions discuss each of the the 7lbd OOD application files like before.sh.erb that will definitely need customization.

### Run a test job in Open OnDemand
[[Running a test job|Running a test job]] covers making some temporary configuration changes, running jobs, and looking in the logs.


## Finishing the Windows VM
These next steps will all be changes that will need to be made permanent to the Windows VM that you built previously.  Launch the VM read-write inside a network namespace to make these changes.  This may be done by creating a [[maintenance copy|Creating a maintenance OOD application]] of the 7lbd_ood code in your own sandbox and launching the VM read-write.  These customizations need to be done on a cluster node inside of a 7lbd job so the SMBD mounts will be available.  Make sure that you are working on a copy of your VM and keep the last few copies of your VM in case you make a huge mistake.  Also make sure to use the soft-link

### Set a "permanent" password for user1
Previously, the password for user1 was set to [[something temporary|create a windows VM Image]] so the password could be left in test scripts.  Now that the initial testing is complete, set the password for user1 to something more permanent.  This password will still be needed to do maintenance on the user1 account.
### Network drives
[[Configure network drives on the VM|Configure network drives on the VM]] by creating persistent mapped drives and adding a hosts file to the VM since there is no DNS server.
### Windows licensing
There are several options for activating Windows licensing.  There are Enterprise licenses for air-gapped Windows systems.  Another option is to boot the VM at least once every 6-months read-write with network access (or via [[proxy server|https://github.com/BYUHPC/spank_iso_netns/wiki#proxies-for-outbound-connections]]) to your institutions KMS server.  Regardless of what you do, this needs to be addressed before your VMs stop working.  

### Software installation
Install all necessary software.  Make sure to log in as user1 and launch all of the software and have sane defaults as part of the user1's profile on image.  This will speed up logins and software load times for everyone if this has already been done on the user1 profile.

## Getting ready for production.
After completing the Windows customizations above, it is time to test the new VM.  

Before we test the new customized VM we need to:

## oodproxy (optional)
WIP
### Install the spank_oodproxy
### Enable spank_oodproxy support in 7lbd

