7lbd simplifies Windows management by utilizing a single base image with temporary, job-specific temporary overlays. This approach ensures that all production Windows VMs start from an identical state, while individual user changes throughout a job are stored in separate overlay file within the `/tmp` directory.  

## Creating Overlay Files

When executed through Open OnDemand, the following command runs within each Slurm job immediately before VM startup:

```bash
qemu-img create -f qcow2 -b /apps/directory/containing/symlink_to_windows_image.qcow2 -F qcow2 /temp/location/for/overlay_image.qcow2
```
This overlay file starts out very small, and will grow in size as a user makes changes to the VM or copies files to the local hard drive of the VM.
## Base Image File Management

The Windows image referenced in the `qemu-img` command above should be implemented as a symbolic link. This implementation enables base image updates without disrupting active VM sessions. QEMU only reads the base image file descriptor when `qemu-kvm` initializes, meaning:

- Existing sessions continue unaffected when the base image is updated
- New sessions automatically use the latest image version
- Previous versions of the base image must be retained until all VMs using them have terminated

## Can overlay files span jobs?

While users could technically create persistent overlay files to use across multiple jobs, this practice is not compatible with the simple, default VM management strategy used in 7lbd.  A VM overlay file is strictly tied to the exact read-only base image that it was created from.  If the base image of an overlay file is updated, when the contents of an old overlay file are merged with this altered base image, there is a high probability that the resulting merge will be corrupt.  

This corruption is not possible for one-time use, job-specific overlay files where the base image is a symlink.  When qemu launches, it follows the symlink to the file descriptor of the base image.  The running qemu process holds on to that file descriptor and does not reference the symlink again.  The symlink can be updated, and running instances of qemu will not be affected.  Qemu VMs can be rebooted, and since the rebooted VM still uses the same qemu process, the VM holds on to the same base image file that matches the user's overlay.  If a VM is shut down, Open OnDemand it will end the job, and a new job will follow the new symlink to the new base image.  That is why the qemu-kvm command is at the end of the script.sh.erb OnDemand script.  Once that qemu-kvm process ends, the job is terminated.


Also note that the use of a temporary overlay file means there are no repercussions to terminating a job running a VM as long as all work has been saved to a network drive.  There will be no corruption of the OS image when skipping a graceful shutdown and simply killing the qemu-kvm process.  

## How to maintain the VM image
If the image is read-only, how do I do maintenance on the image?  See this article: [[Creating-a-maintenance-OOD-application]].
