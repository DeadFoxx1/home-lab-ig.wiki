# Portainer
> Defined in portainer.yml:
```yml
name: portainer

services:
  portainer:
    container_name: portainer
    image: portainer/portainer-ce:lts
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
    restart: unless-stopped
    expose:
      - 9000
    networks:
      - portainer_network

volumes:
  portainer_data:

networks:
  portainer_network:
```
> docker-compose.yml:
```yml
# config...
networks:
      - portainer_network
# config...
include:
  - portainer.yml
```
> nginx.conf:
```nginx
location /portainer/{
      proxy_pass http://portainer:9000/;
    }
```
# About:
A docker monitoring panel:   
[portainer-ce-lts](https://hub.docker.com/r/portainer/portainer-ce)     

# Why tho?  
I've gotten super comfortable with the docker cli but I wanted an easier way to manage docker containers on my server from my phone.  
This also allows others who don't know the cli an option to do various docker things ig.

# Sources:
I based this project on the following sources:  
[Deploying Portainer behind nginx reverse proxy](https://docs.portainer.io/advanced/reverse-proxy/nginx) (they use [nginx-proxy](https://hub.docker.com/r/nginxproxy/nginx-proxy) instead of nginx)    
as well as a random reddit post about trailing slashes in nginx.conf that I couldn't find :P

# Access:
Nginx is open on port 443 and portainer can be accessed using https://hostname/portainer  
(in my case it was https://raspi.local/portainer because that's what my server's hostname was)  
the admin username and password is set when you first load the page  