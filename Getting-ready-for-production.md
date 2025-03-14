WIP


Verify it is all working:
Boot the VM in your production 7lbd app.
   Read-only
   Network Namespace
   Make sure it boots
   Samba server should be there
   

Mapped samba drives
  
   Try from several different user accounts

Re-enable the checks in the after.sh.erb script.
This will prevent user tickets of "it doesn't work" because they clicked on the button before it was ready.
Change after.sh.erb back
```
# after.sh.erb
rdp_up=false
smb_up=false
guacd_up=false
vm_ready=false
```