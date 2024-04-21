### To change the default SSH port number ?

`vi /etc/ssh/sshd_config` and search for directive `Port 22`. Change its value to some other non-engaged port number, like 2024. Save the file and restart SSH Daemon. `service sshd restart`. 

### 2. How to access your server without password ?

Generate keys using `ssh-keygen` and copy the public key to the authorized keys, and restart the server. 

### 3. For some security reason, you need to disable the direct root login to your server? What would you do?

Change `PermitRootLogin` in the ssh configuration file to **Yes**.

### 4. To allow/deny only for some users or Groups

In the config file,  `vi /etc/ssh/sshd_config`

For Users: `AllowUsers user1 user2` `Denyusers user1 user2`

For Groups: `AllowGroups group_1 group_2` `DenyGroups group_1 group2`

To allow only a specific subnet: `AddressFamily 132.143.45.0/24`


### 5. How to speed up the data transfer in SCP ?

By using blowfish, 

`scp -c blowfish root@host:/home/crybit/* /home/crybit`

### 6. Commonly used parameters in SCP ?

```
-p : Preserves modification times, access times, and modes from the original file.
-r : Recursively copy entire directories.  Note that scp follows symbolic links encountered in the tree traversal.
-U : Remove source files after coping them to the destination.
```

### 7. To show a banner while logging in, 

In SSH configuration file, there is a directive to specify the banner file. This directive is “Banner.”
How to do it?

Step 1 : SSH to server as root user.
Step 2 : Create a file with preferred texts anywhere.

`vi /etc/ssh/mybanner.txt`

This server is for authenticated users... Your activities are under surveillance.

Step 3 : Open SSH configuration file.
Step 4 : Search for “Banner.”
Step 5 : Add the file location:

`Banner /etc/ssh/mybanner.txt`

Step 6 : Restart SSH daemon.





