# pull image
docker pull tcbenkhard/centos6-jdk7

# build ssh image

## docker run -i -t tcbenkhard/centos6-jdk7 /bin/bash
## install Openssh
### yum -y install openssh-server
### yum -y install openssh-clients
### vi /etc/ssh/sshd_config 
   PermitRootLogin without-password 改为 PermitRootLogin yes
   service sshd restart
### passwd root 
### exit
## docker ps -l get containerId or containerName
## docker commit -a "xiangjing" -m "ssh images" containerName xiangjing/centos6-jdk7:ssh
## docker images

##docker run -d -p 50001:22 imageName /usr/sbin/sshd -D


