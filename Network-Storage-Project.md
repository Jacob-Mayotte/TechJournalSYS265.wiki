
Introduction:
For the Network Storage Project our group; Max Berry, Max G, Zach Longo, Sid, and Jacob, researched, configured, then deployed MooseFS service. The goal of the project was to deploy a service that utilizes a remote file service for its storage. We utilized 7 different virtual machines in 1 cluster which consisted of 3 CentOS’s, 3 Ubuntu’s and 1 Windows server. The group also used a client machine (Windows GUI) to access the web browser. 

MooseFS Cluster Architecture:















Requirements + Networking 

Computer Name
IP Address
mgmt01- (client)
10.0.5.10
moose01 (Master Server)- CentOS 7
10.0.5.20
Moose02 (winserver) 
10.0.5.21
moose03 (ubuntu)
10.0.5.22
moose04  (MetaLogger) CentOS 7
10.0.5.23
moose05 (Chunk 1) CentOS 7
10.0.5.24
moose06  (Chunk  2) CentOS 7
10.0.5.25
Mooseubuntu1- (Client 1)
10.0.5.26
Mooseubuntu2 (Client 2)
10.0.5.27


Created Named Adm Accounts on each box: 
Username: moose
ALL Passwords: Password123





CONFIGURATION + BUILD FOR MOOSEFS CLUSTER: 
Master Server Build:  

In the master server the goal was to create a machine that will control and manage MooseFS. We used CentOS 7 to host the MooseFS Master Server. 

To install MooseFS Master Server, update the repositories: 

curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS
curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo






Install Master Server and Web GUI

yum install moosefs-master moosefs-cgi moosefs-cgiserv moosefs-cli



This will add the necessary application packages to the system.
Update Firewall:

By default Firewallcmd does not allow MooseFS ports and service to run.
Also allow for Http service 

Run:

firewall-cmd --zone=public --add-service=http --permanent
firewall-cmd --zone=public --add-port=9425/tcp --permanent
firewall-cmd --zone=public --add-port=9419/tcp --permanent
firewall-cmd --zone=public --add-port=9420/tcp --permanent
firewall-cmd --zone=public --add-port=9421/tcp --permanent
firewall-cmd --reload



Now navigate to MooseFS GUI to ensure proper configuration and functionality before continuing the build process. Enter on the URL: 10.0.5.20:9425 or moose01:9425



💡When accessing MooseFS GUI for the first time you may be asked to provide a hostname for the system hosting MooseFS Master Server.


CentOS 7 Metalogger Build:

💡All commands were run as root user. The Metalogger is hosted on CentOS 7


First - Add the MooseFS repository to the MetaLogger system:

curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS

curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

Once the repository is added we can now install the Metalogger:

yum install moosefs-metalogger

Once Metalogger is installed we must configure the system hosting metalogger to interact with the Master so our cluster works properly. To add this configuration so the service can communicate with Master Server do the following: 
First change directories: cd /etc/mfs
	Ensure you are in the correct directory with: ls (Should see mfsmetalogger.cfg in response from console)
Now edit the configuration file with any editor of your choice, for this we use vi:
Vi mfsmetalogger.cfg
Once in the file enter edit mode and navigate to the portion of the file that looks like this:

Notice the uncommented line starting with: MASTER_HOST? 
This is how we can point the system to the Master Server.
Make the correct adjustments to the line by editing the MASTER_HOST = (hostname of master server) (Notice that we added moose01 The name of our master server)

Before starting the service we must allow the following ports through our firewall so the MooseFS cluster can function properly:
To add the port specific to MooseFS: 
firewall-cmd --zone=public --add-port=9422/tcp --permanent
Make sure to reload the firewall so the rule can be put into effect: 
firewall-cmd --reload
Now to enable and start the MooseFS Metalogger: 

To enable to the service run: 
systemctl enable moosefs-metalogger
To start the service run: 
systemctl start moosefs-metalogger

Now reboot the system just to ensure all of the changes are taking effect. 
reboot

To check that what was just built is configured correctly you should now be able to on the MooseFS GUI the metalogger system that was just added to the MooseFS cluster. The change can be seen after clicking the ‘servers,’ tab on the GUI. It will look like so: 

CentOS 7 Chunkserver Build: 


💡You will have to be in root for all of this to work. You will also want to repeat these steps for both Chunk Server 1 and Chunk Server 2. MAKE SURE TO CHANGE mfschunk1 TO mfschunk2 WHEN REPEATING THESE STEPS.

Start off by installing the repositories with the curl command

curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS
curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

Next you are going to want to install the moosefs-chunkserver

yum install moosefs-chunkserver

After the successful installation of the moosefs-chunkserver you want to configure it to the master server

cd /etc/mfs
vi mfsmetalogger.cfg

After the configuration to the master server you want to create a partition

parted -l
parted --align optimal /dev/scb
(parted) mklabel gpt
(parted) mkpart mfschunks1 0% 100%
(parted) q
After the partition has been created, you want to install dependency
yum install xfsprogs
mkfs.xfs /dev/sdb1
After dependency has been installed, you want to edit the fstab file
vi /etc/fstab
Once inside the file add:
/dev/sdb1/     /mnt/mfschunks1     xfs     defaults     0     0
Save and exit out of the file
Next you want to create a new directory, mount it, change the owner and then change permissions.
mkdir /mnt/mfschunks1
mount /mnt/mfschunks1
chown mfs:mfs /mnt/mfschunks1
chmod 770 /mnt/mfschunks1
Finally you are going to want to edit the mfshdd.cfg
Use the command vi /etc/mfs/mfshdd.cfg
Once in the file, add /mnt/mfschunks1 at the bottom of the file.

Save and close out of the file
Enable, start and check the status of your chunk server
systemctl enable moosefs-chunkserver
systemctl start moosefs-chunkserver
systemctl status moosefs-chunkserver
After the Enable, Start and Status commands, you should see a window like this:

Ubuntu 20.04 Ubuntu Client Build: 

💡Before any of this run apt update and apt upgrade to make sure everything is up to date

In this build you need to add the following Moose Key:

wget -O - https://ppa.moosefs.com/moosefs.key | apt-key add -

Install Version of Ubuntu
echo "deb [arch=amd64] http://ppa.moosefs.com/moosefs-3/apt/ubuntu/focal focal main" > /etc/apt/sources.list.d/moosefs.list
Once those commands are run, you will be able to install the clients and configure them appropriately.

Add the MooseFS repository: 
curl "https://ppa.moosefs.com/RPM-GPG-KEY-MooseFS" > /etc/pki/rpm-gpg/RPM-GPG-KEY-MooseFS
curl "http://ppa.moosefs.com/MooseFS-3-el7.repo" > /etc/yum.repos.d/MooseFS.repo

Once the repository is added MooseFS client and dependencies must be installed:
apt install fuse fuse-devel
apt install moosefs-client
Now you can mount the Ubuntu machine to MooseFS Master server (moose01 in this build)
mkdir -p /mnt/mfs (makes directory)
mfsmount /mnt/mfs -H (hostname of master server)


Ubuntu 20.04 Ubuntu Apache Client Build: 

💡Before any of this run apt update and apt upgrade to make sure everything is up to date





Test Script:








Test Video:

Resources:
https://moosefs.com/download/ 
https://github.com/CyPH3RSkULL5/Network-Storage-Project/wiki/Project 
https://burnhamforensics.com/2019/04/06/moosefs-build-and-installation-guide/
https://github.com/coledavisbrand/MooseFS/wiki
https://docs.google.com/document/d/1wPiMf8K1QqA8AwKV5ZQ9KHDTo98vetb04hXbzuaSLhU/edit

