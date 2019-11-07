# Allow sudo to run commands as certain user without password 

Sometimes one user account (`yourusername`) is used to connect to the server and another account (`targetusername`) should be used to run `bin/magento` command. Also, this account can be called [Magento file system owner](https://devdocs.magento.com/guides/v2.3/install-gde/prereq/file-sys-perms-over.html) or sometimes referred to as the command-line user.

To run commands as a Magento file system owner user, MagentoWizard uses `sudo -u targetuser` command, and your Linux system should be configured to allow the use of that command without entering a password.

1) Open the /etc/sudoers file (as root, of course!) by running: `sudo visudo`.
2) At the end of the `/etc/sudoers` file add this line: 
```
yourusername ALL=(targetusername) NOPASSWD:ALL. ...
```
3) Finally, open a new terminal window and try to run command `sudo -u targetuser bin/magento`. You should not be prompted for your password!