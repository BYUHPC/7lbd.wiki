A [[SPANK plugin|https://slurm.schedmd.com/spank.html]] for Slurm is a way for systems administrators to run site-specific code as a part of the execution of a Slurm job.  It can be used to modify the behavior of commands such as sbatch, salloc or srun.  7lbd uses the spank_iso_netns SPANK plugin to create a network namespace for the job being run.  The SPANK plugin is code that modifies the Slurm software on the compute nodes in your cluster, not the Slurm controllers.

There are 3 files associated with the spank_iso_netns plugin:
- **spank_iso_netns.c** This is the core of the SPANK plugin.  You should not need to change any of the code here.
- **setup_script**  This is the code used by the plugin to create the network namespace.  This code may need to be modified.
- **http_proxy_fd.js**  An experimental proxy server used to provide license server and other external network access to VMs running inside the namespace.  This script appears to work, but needs more testing and possible development.

### Compile and install the plugin
Download and compile the spank_iso_netns.c plugin as per the [[plugin's instructions|https://github.com/BYUHPC/spank_iso_netns/wiki#installation]].
```
$ gcc -I/usr/local/src/slurm -fPIC -shared -o spank_iso_netns.so spank_iso_netns.c
```
Copy the newly compiled .so library to a permanent location on your compute node.

plugstack.conf is the config file used by Slurm to know how to handle Spank plugins on each compute node.  Create (or modify) the plugstack.conf configuration file in your client's Slurm config folder.  Often /etc/slurm or similar.  This will depend on your system.  In the plugstack.conf, include the line:
```
optional /path/to/your/slurm/spank_iso_netns.so setup_script=/path/to/your/spank_iso_netns/setup_script
```
In that plugstack.conf file, "optional" means that jobs are not required to use the plugin.  If a Slurm job sees parameters for this plugin, then Slurm will use the plugin.  Otherwise, the plugin will not be used.  Next, we specify the permanent path to the newly compiled .so plugin.  And finally, the path to the setup script called by the plugin that you may need to customize.

### setup_script

### Test the plugin