**The following is a brief tutorial on how to connect via SSH in Ubuntu:**

***

Step 1: Install SSH-SERVER on destination machine with "sudo apt-get install openssh-server". Install SSH-CLIENT on terminal machine with "sudo apt-get install openssh-client" 

Step 2: Backup the sshd config file by running the command "sudo cp /etc/ssh/sshd_config1". Edit the file with "sudo gedit /etc/ssh/sshd_config", change ports if necessary and add the line "AllowUsers [User]" to allow remote connection.   

Step 3: After editing the sshd_config, save, and restart by runing the "sudo systemctl restart sshd.service" command.

Step 4: Take note of destination IP with the "ifconfig" command and add the user and password to the destination machine with "sudo adduser [username]".

Step 5: Finally, to connect in Windows via PuTTy, enter the destination IP and login info. Alternatively, in Ubuntu open terminal and run "ssh [username]@[ip-address]" and enter password when prompted. 