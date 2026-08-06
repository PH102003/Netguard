
First thing, prepare and install applications.

### Install GNS3

`sudo add-apt-repository ppa:gns3/ppa
`sudo apt update
`sudo apt install gns3-gui gns3-server

### Install Docker Engine

Installing Docker Engine, which can be downloaded on this link (can be the desktop version, but i will be using only via terminal).

https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

Add your Linux user to the docker, ubridge, wireshark and kvm groups after installing GNS3.

`sudo usermod -aG  docker $USER
`sudo usermod -aG ubridge $USER
`sudo usermod -aG wireshark $USER
`sudo usermod -aG kvm $USER

### Download VyOS

 ?? *Why use VyOS* ??
 
VyOS is a NOS (Network Operating System).  This makes him support lots of network features, such as dynamic routing, redundancy protocols and other stuff. Also, since this whole project is being made on a local machine, it has really low hardware usage. 

To download the ".iso" file, go to this link and download the latest "Available Build":

https://vyos.net/get/nightly-builds/

After downloading it, go to "Edit > Preferences > Qemu VMs > New ". After it, put your new Qemu VM name, select your 'Qemu binary', allocate how much RAM you will be using (i used 1024 MB) and on the "Disk Image" window, select the ".iso" file you downloaded. After it, this should appear in your Qemu VM templates:

![[Pasted image 20260728210655.png]]





