Getting 7lbd installed and configured might require a relatively lengthy [[installation process|Installation-Guide]], but it is significantly less work to install and maintain than an entirely separate traditional Windows infrastructure for high-performance computing (HPC). There are [[many advantages|Comparing 7lbd with traditional Windows infrastructure]] to running 7lbd compared to maintaining a separate traditional Windows network for HPC. Please note that this Wiki contains dozens of lengthy articles, but this is not because 7lbd is overly complicated. It is because managing Windows under 7lbd is so drastically different than the "normal" way, it requires a great deal of discussion.

## Major Installation Steps

### Getting a VM Working on Your Cluster
The first section of the installation guide, "[[Build and test a Windows VM|Installation-Guide#build-and-test-a-windows-vm]]", guides you through creating and running a VM on your cluster. Next, we will connect to the VM console of your VM using noVNC to ensure that the VM boots properly. After verifying VNC, we will build and configure the custom Guacamole Lite client, and then use it to connect to the VM.  All of these installation and testing steps are executed interactively and do not involve running any jobs on the cluster. 

### Running VMs in Open OnDemand Jobs and Adding Security
The next section of the installation guide, "[[Get Windows jobs running in Open OnDemand|Installation-Guide#get-windows-jobs-running-in-open-ondemand]]", explains how to run these VMs as Open OnDemand jobs in Slurm while incorporating essential security measures. In this stage, you will configure the 7lbd jobs to run in a network namespace using the [[spank_iso_netns plugin|https://github.com/BYUHPC/spank_iso_netns]]. You will also install the 7lbd app in Open OnDemand and begin running test jobs. 

### Finishing the Windows VM
After running a bare-bones VM as a job on your cluster, the next step is to make the VM useful to your users to get work done. This involves configuring and testing user file access, adding Windows startup scripts,  and installing any necessary end-user software.

### Getting ready for production
This is where we try out our finished VM and undo any temporary settings made along the way.

### Proxy access from RDP clients (optional)
If your users want to access 7lbd Windows desktops directly from a native RDP client (such as Remmina, FreeRDP, or MSTSC), this option is possible using BYU's [[spank_oodproxy|https://github.com/BYUHPC/spank_oodproxy]] solution for Open OnDemand. This solution requires a custom proxy server, the spank_oodproxy plugin, and the 7lbd oodproxy mTLS connector. Additionally, users will need a browser plugin on their client computers to manage the proxy tunnels and launch their RDP software through the tunnel.
```