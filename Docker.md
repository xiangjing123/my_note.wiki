# docker install
yum -y install docker

# start docker service
service start docker

# show images 
docker images

# show container of run 
docker ps

# docker start container
docker run [-d] imageName [COMMAND]

# docker stop container
docker stop container_name|containerId

# dowload  docker image
docker pull imageName

# commit docker
docker commit -a -m container_name|containerId imageName

# create dokcer
docker build









