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

Next was to configure OpenSSH on mgmt with powershell. I ran these commands to do so:
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

Then I set powershell to the default shell for ssh. I ran these commands to do so. 
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
I was then able to ssh into mgmt01 from controller. 

Few steps that were direct to deliverables. 
Next was to configure chocolatey so I could install windows packages via ansible. I first had to create a new playbook named windows_software.yml. This is a playbook using built in ansible functionality as opposed to a download role. The playbook was configured like so: 
![image](https://user-images.githubusercontent.com/71035380/156502076-9e56ab3f-1105-471b-8331-7f9325f7fae6.png)

Used this screenshot because I altered my windows config file so when I catted it - it wasnt not representative. 
I then ran ansible-playnook -i inventory.txt roles/windows_software.yml -u jacob.mayotte-adm@jacob.local --ask-pass

I was able to install notepad++ by changing the file like so: 
![image](https://user-images.githubusercontent.com/71035380/156502248-b4620d6e-fd71-4acb-bdd7-3aca83b7666b.png)
Followed by ansible-playnook -i inventory.txt roles/windows_software.yml -u jacob.mayotte-adm@jacob.local --ask-pass
