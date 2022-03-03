For this weeks lab we dove deeper into Ansible. The first task was to network each box. Due to each box being a different OS or at least a variation I had configure the network differently. The controller box is based in Ubunutu meaning I had to utilize netplan. I attached a screenshot below as this was an area I struggled with due to indentations. I then utilized nmtui for the linux based boxes which was easy going. At first none of the boxes could ping anything, then I realized I had to wired them. Once I fixed that I could ping by IP from each box. I then added the DNS records for each box. This was easy peasy as I have done this plenty of times too (MGMT Server Manager).  
![netplan](https://user-images.githubusercontent.com/71035380/156288416-0cbd09f1-a453-4dee-8c67-8335fe123221.png)
Next was to install ansible. This was done with: sudo apt install ansible sshpass python3-paramiko
Ensuring connection with: ansible --version
Then I had to make a directory named sudoers.d/sys265 on all the systems. The file sys 265 contained a one liner; deployer (tab) ALL=(ALL) (tab) NOPASSWD:ALL
This was allowing the deployer sudo user elevation without a password. To do this though I had to first create the key. ssh-keygen. Once this was completed I could access sudo powers via deployer on all boxes. Next was to configure ansible/roles. ansible being the parent directory to roles. then I had to echo the inventory.txt file which included both ansible hostname. Then I ran the first playbook with: ansible all -m ping -i inventory.txt which provided successes. 
![image](https://user-images.githubusercontent.com/71035380/156499823-ca118f89-73af-4e96-929d-a226607655f9.png)
I then updated inventory.txt and included [webmin] between ansible1 and ansible2. 
![image](https://user-images.githubusercontent.com/71035380/156499928-880daec2-6521-4419-a29b-76d119296849.png)
I had to create webmin.yml. A script including: 
![image](https://user-images.githubusercontent.com/71035380/156500027-7b60de62-f4e2-4c49-a0b0-4bc32401e3d1.png)

I then ran the playbook with ansible-playbook -i inventory.txt roles/webmin.yml This was successful as the tasks that were supposed to be skipped, were skipping and the tasks that needed to be configured worked properly.

![image](https://user-images.githubusercontent.com/71035380/156501041-41511be9-33e8-4d88-ad22-9487f9fe1ba8.png)