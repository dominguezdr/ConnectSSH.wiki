**The following is a brief tutorial on how to connect via SSH in Ubuntu:**

***

Step 1: Install SSH-SERVER on the destination machine with the command "sudo apt-get install openssh-server". 

Step 2: Backup the sshd config file by running the command "sudo cp /etc/ssh/sshd_config1". Edit the file with "sudo gedit /etc/ssh/sshd_config" and add the line "AllowUsers [User]".   

Step 3: After editing the sshd_config, save, and restart the process by runing the "sudo systemctl restart sshd.service" command.

Step 4: Take note of destination IP with the "ifconfig" command and add the new user and password to the destination machine with the "sudo adduser [username]" command.

Step 5: Finally, to connect in Windows via PuTTy, enter the destination IP and login info. Alternatively in Ubuntu, open the terminal and run "ssh [username]@[ip-address]" enter password when prompted. 