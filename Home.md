**The following is a brief tutorial on how to connect via SSH in Ubuntu:**

***

Step 1: Install SSH-SERVER on destination machine with "sudo apt-get install openssh-server" and install SSH-CLIENT on terminal machine with "sudo apt-get install openssh-client" 

Step 2: Backup the sshd config file by running the command "sudo cp /etc/ssh/sshd_config1". Then edit the file with the command "vim /etc/ssh/sshd_config" and remove the comment (#) from "passwordauthentication" on line 52. Insert by pressing "i" and save by pressing ":wq"

Step 3: After editing the sshd_config, save, and restart by runing the "sudo systemctl restart sshd.service" command

Step 4: Take note of destination IP with the "ifconfig" command and add the user and password to the destination machine with "sudo adduser [username]"

Step 5: Finally, to connect in Windows, open PuTTy and enter the destination IP and login info when prompted. Alternatively, in Ubuntu open terminal and run "ssh [username]@[ip-address]"