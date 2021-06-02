Welcome to the info gathering wiki!

# How to create docker image and push to docker hub

make sure to create a repository before pushing the image (https://hub.docker.com/repositories)

```
docker commit <containername>
docker commit serene_visvesvaraya

docker images
docker tag fga5cd44ggg5 python3_twint
docker rm serene_visvesvaraya


docker run -it python3_twint


docker tag python3_twint:latest byteshiva/python3_twint:2.1.4  
docker push byteshiva/python3_twint:2.1.4  

docker tag python3_twint:latest byteshiva/python3_twint:latest  
docker push byteshiva/python3_twint:latest  

```