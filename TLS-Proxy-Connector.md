The Microsoft Windows TLS Proxy Launcher is used to connect to a Windows VM running on a cluster node directly from a Windows mstsc client running on a user's computer.  If configured, the Open OnDemand job will configure the proxy to allow connections to the VM through the custom proxy, and will also allow the connection into the network namespace.  The Windows TLS Proxy Launcher downloads a config file from the Open OnDemand interface and uses the certificates and configuration information in that file to establish a connection through the proxy to the Windows VM running on the compute node.  The user will have to install stunnel and the launcher on their Windows computer, but will then have native RDP access through MSTSC.

## Server Side Prerequisites 
In order to make direct connections to a Windows VM running in an Open OnDemand job using mstsc, several components must be installed and configured.
* Must have running Windows VMs as Open OnDemand jobs
* The custom TLS OOD Proxy must be installed, configured, and running
* The oodproxy-register Spank plugin for Slurm must be installed and configured
* submit.yml.erb must contain adequate iso-netns-listeners and --oodproxy-register=1
* tls_proxy_enabled=1 in before.sh.erb

## Client Side

### Installing the Windows TLS Proxy launcher
To install the launcher, first [[download and install stunnel for Windows| https://www.stunnel.org/downloads.html]].  Then download the Windows launcher and install it.

### Using the launcher
To establish a connection to a Windows VM, start a relevant Open OnDemand job, then on the job card in "My Interactive Sessons" click "RDP".  The browser will download the necessary config file and the launcher will run a PowerShell script that handles the rest of the session for you.  It will start stunnel and launch mstsc.exe with all of the appropriate parameters.  When the RDP window is closed, the PowerShell script will close stunnel and exit.

