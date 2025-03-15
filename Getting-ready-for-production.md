[[Installation Guide|Installation-Guide]]

[[Previous installation step: Finish Windows VM|Finish Windows VM]]
### After.sh.erb
Re-enable the after.sh.erb script by re-naming it back to after.sh.erb  This will prevent user tickets of "it doesn't work" because they clicked on the connection button before it was ready.

Run a job and make sure that the timing of the after.sh.erb script is working correctly.  Make sure that the timeout isn't too short and that the job is working correctly.  Check the logs for output from the after.sh.erb script.

### VM checks
- Make sure your mapped samba drives are there
- Make sure that nothing on your network is accessible from the VM
- Try running 7lbd from several different user accounts to make sure all the drives are mapped as desired
- Test all of your software and make sure it works and can save files to your samba shares



```