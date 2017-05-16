**The following is a brief tutorial on how to connect via SSH to Ubuntu:**

***

Step 1: Install SSH-SERVER on the destination machine with the command "sudo apt-get install openssh-server". 

Step 2: Edit permissions, forward ports, add splash-screens, and specific configurations with the "sudo gedit /etc/ssh/sshd_config" command, for more information run the "man sshd_config" command. 

Step 3: After editing the /etc/ssh/sshd_config file, save and restart the sshd server by using the "sudo systemctl restart sshd.service" command.

Step 4: Take note of destination IP with the "ifconfig" command.

Step 5: Add the desired user to destination machine with the "sudo adduser [username]" command.

Step 6: Connect via PuTTy or terminal by entering the destination IP and login info with the command "ssh [username]@[ip-address]".