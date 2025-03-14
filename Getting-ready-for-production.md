WIP

### Testing the Powershell startup script
Part of finishing the Windows VM
Change the before.sh.erb back
comment out the win_password line
Make sure the smbios line is in the qemu command
You want the startup script to run
It will use whatever password is in the rdp_credentials file
we still have win_password manually set

Verify it is all working:
Boot the VM in your production 7lbd app.
   Read-only
   Network Namespace
   Make sure it boots
   Samba server should be there



Boot the VM again

Check for startup script changing password
Boot the VM and see if the password has changed.
   look in the rdp_credentials file
   if the credentials file has a temporary password and guacamole logs in, then it is functioning
   check the username/password in the smbios
   try to log in with the VM Console with the password from the rdp_credentials file
   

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