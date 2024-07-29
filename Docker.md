Lancer une image Docker :
 `docker run -d -p 80:80 docker/getting-started`  
- `-d` : run the container in detached mode (in the background)
- `-p 80:80` : map port 80 of the host to port 80 in the container
- `docker/getting-started` : the image to use

Monter une image Docker via un fichier docker-compose.yml :  
`docker-compose --file ./docker-compose.yml up -d --remove-orphans`  

Visualiser les volumes :  
 `docker volume ls`  

Supprimer un volume :  
 `docker volume rm [volume_name]`  

Lister les images disponibles sur l'ordinateur :
 `docker images`  

Lister les conteneurs disponibles sur l'ordinateur :
 `docker ps`  

Lister les conteneurs encours de fonctionnement (actifs) :  
 `docker container ls`  

Télécharger des images Docker (de Docker Hub) :
 `docker pull nom_image`  

**[<DevOps](DevOps)**