# S Drive

Outside the campus, use the [NEU-VPN](https://vpn.northeastern.edu/global-protect/login.esp) service. Then use your COE credentials and one of the following cases:
## Windows:
My Computer > Tools > Map Network Drive. Server: \\129.10.32.90\spiral. Authenticate with your COE/ECE username and password. {Strongly Suggested: Map as S drive.} In the login credential entry window, for username use WINCOE\your_coe_username so that the domain is set properly for your remote connection attempt. For CLI gurus:  ```net use s: \\129.10.32.90\spiral /u:WINCOE\user pass```
## Linux:
Remote login to bspiral.coe.neu.edu with your COE/ECE credentials. The disk space is mounted on /bspiral.  You can log in to spiral via SSH on port 27, and use SFTP to transfer files (sftp -oPort=27 user@spiral.coe.neu.edu).
If you are root on your own Linux desktop, you can use "smbmount" to mount the bspiral share via Samba.  Support for smbfs must be compiled into your kernel for smbmount to work.
## Mac: 
Go to Finder>Go>”Connect to Server” and enter Server Address “smb://129.10.32.90/spiral” and click “+”. Click on Connect and make sure to set credentials to Connect As “your_coe_username” with your_coe_password.