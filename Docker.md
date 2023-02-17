Lancer une image Docker :
- `docker run -d -p 80:80 docker/getting-started`  
 - `-d` : run the container in detached mode (in the background)
 - `-p 80:80` : map port 80 of the host to port 80 in the container
 - `docker/getting-started` : the image to use


Liste des images disponibles sur l'ordinateur :
- `docker images`  

Liste des conteneurs disponibles sur l'ordinateur :
- `docker ps`  

Liste des conteneurs encours de fonctionnement :
- `docker container ls`  

**[<DevOps](DevOps)**