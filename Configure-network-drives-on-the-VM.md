This line of code in the script.sh.erb is key to this next step:

```
-netdev user,id=net0,net=169.254.100.0/24,dhcpstart=169.254.100.15,host=169.254.100.2,hostfwd=tcp::3389-:3389 \
```
Among other things, [[the above netdev parameter|qemu kvm command line#Network Configuration]] in the [[qemu-kvm command line|qemu kvm command line]] states what IP address the host computer will use inside the network namespace.  In this case, the host IP address is set to 169.254.100.2.  That means our samba shares will be accessed at the address \\169.254.100.2\sharename.

This won't look exceptionally great to our users, so let's edit the c:\windows\system32\drivers\etc\hosts file on our Windows VM as Administrator and create an entry for 169.254.100.2.  This is the same concept as editing the /etc/hosts file in Linux as root.  In our case we added the following line at the end of the hosts file:
```
169.254.100.2  orc
```

Now our shares are accessible at the path \\\orc\sharename instead of \\\169.254.100.2\sharename

Now as user1, in the File browser, right click on "This PC" and select "Map Network Drive".  Select a drive letter, fill in the path to your samba share (\\orc\sharename) and be sure to select "Reconnect at sign-in".  So for instance, if we set the h: drive to be \\orc\home, and in our samba config in OOD we set the "home" share to be \home\$USER, then the h: will be every user's own home folder on the Linux host, but inside the VM.  Repeat this process for as many shares as you need to set up.

![map_drive](https://github.com/user-attachments/assets/fd3bdc44-08d9-4c00-baf2-1116eaee7e65)
