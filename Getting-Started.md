
Getting 7lbd installed and configured might require a relatively long [[installation process|Installation-Guide]], but it is [[significantly less work to install and maintain than an entire separate Windows infrastructure|Comparing 7lbd with traditional Windows infrastructure]].  There are just so many advantages of running 7lbd over running a complete separate traditional Windows network for HPC.

## Major Installation steps

### Getting a VM working on your cluster
The first section of the installation guide "[[Build and test a Windows VM|Installation-Guide#build-and-test-a-windows-vm]]" has the goal of creating a VM, and just getting it to run on your cluster.  First we connect to the console of the VM using noVNC to make sure that the VM will actually boot.  After that, we build and configure the custom Guacamole Lite client, and connect to the VM running on your cluster with Guacamole.  The custom Guacamole Lite client and server allow connections to the VM from a web page using the native Windows RDP protocol.  All of the above steps are done by either following instructions from the Wiki, or by using scripts provided with the 7lbd project to speed up the process.  All of the above steps are done interactively and do not involve running any jobs on the cluster.  Up to this point, we are not overly concerned about Windows security, mostly getting things to run.

### Running VMs in Open OnDemand jobs and adding security
The next section of the installation guide "[[Get Windows jobs running in Open OnDemand|Installation-Guide#get-windows-jobs-running-in-open-ondemand]]" is where we start running these VMs as Open OnDemand jobs in Slurm and will start adding security.  We will configure the 7lbd jobs to run in a network namespace using the ISO NETNS Spank plugin.  We will also install the 7lbd app in Open OnDemand and start running test jobs.  We will focus only on getting the Guacamole and noVNC connectors working here.

### Windows Customizations
After getting a VM running in a job on your cluster, then the next step is to make this VM useful to your users long-term.  We will need to configure user file access, activate windows, and install any necessary software.

### TLS Proxy
If your users want to access 7lbd Windows destkops directly from a native RDP client like Remmina, FreeRDP or MSTSC, this is possible using BYU's TLS Proxy for Open OnDemand.  This requires a custom server, as well as an additional Slurm Spank plugin, and code run as part of the OnDemand job to make this happen securely.  In addition to these requirements, users will need a browser plugin on their client computers to manage the proxy tunnels and launch their RDP software using the tunnel.