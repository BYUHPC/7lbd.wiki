### The user1 account
With 7lbd there is only one read-only VM that is shared by every running Windows VM on the cluster.  They are all booted off the same read-only "golden image", but each VM has it's own overlay file in the job's /tmp directory to allow each running VM to be separate.  When each job completes, that overlay file is deleted with all of the other job's temporary files.  These running VMs are each in their own network namespace with no external routes, so they cannot see each other on the network, or any kind of Active Directory controller.  Because of this isolation, there is no reason to run sysprep on the image to make each of the machines unique.  These Windows VMs will only ever see the other job processes on their own separate network.

The Windows VM "golden image" only needs two accounts, an Administrator account and a shared unprivileged account for regular Open OnDemand users.  We use the username "user1", but any name should work.  It just needs to be consistent between the operating system and the various Open OnDemand scripts.

### Changing the user1 password at boot
When the Windows VM boots, there is a scheduled task that runs as "system" that looks at the SMBIOS of the VM to see if there is a username and a password field in the vendor strings.  These vendor string fields are usually used for things like computer model numbers, service tags, etc.  In our case, we are storing the temporary, job-specific password for the user1 account in the SMBIOS.  Storing the temporary user1 password in the SMBIOS is not a security vulnerability in our case because this VM is not a multi-user VM.  Each 7lbd job is a separate VM.  If you have access to the machine to see the password, you don't need the password. 

### Shared account and profile
There are some definite advantages and disadvantages to having all users share one user account.
- Advantage:  Logins are always super-fast.  Because all users share the same user1 profile, logins are lightening fast. There is no login delay for profile creation.  
- Disadvantage: Because all users share the same profile on a read-only VM, it is important to choose some sane defaults because everyone will be sharing them.  Users may be able to change some settings after they log in, but when there job is complete, all of the changes they may have made to the profile will be lost when their job ends.  

### User file access
If all users log into the VM as user1, how can they access their files as themselves?  This situation is handled by smbd running as the user in a network name space as explained in [[this article|User-File-Access]].

### Active directory
With all users sharing the user1 profile, there is no need for an active directory.  The user1 user is not accessing any network resources and therefore does not need to be unique.

### My institution doesn't allow shared accounts...
There can be many good reasons for this type of policy.  Before discounting 7lbd and deciding that it would not be allowed at your institution, discuss how Windows in this situation is nothing more than a large container for running software.  Users have no network access, they have no administrative rights, and they cannot make any lasting changes to the VM, because the VM is read-only.  All a user can do in this container is change files on their own network drives.  This situation is no different than if they logged in and used Matlab or VSCode on your systems.  There are no more or less logs left than any other Open OnDemand application.  There are still logs on the cluster node, on the job scheduler, web servers, for Open OnDemand application, on the file servers, etc. Just the same as for any of your other Open OnDemand applications. 