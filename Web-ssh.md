# Web ssh  
> Defined in ssh.yml:
```yml
name: ssh

services:
  ssh-server:
    image: linuxserver/openssh-server:latest
    container_name: ssh-server
    hostname: ssh-server
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - PASSWORD_ACCESS=true
      - USER_NAME=Dfox
      - SUDO_ACCESS=false
      - USER_PASSWORD=password
    networks:
      - webssh_network
    expose:
      - 2222
    restart: unless-stopped

  wetty:
    image: wettyoss/wetty
    container_name: wetty
    environment:
      - SSHHOST=ssh-server
      - SSHPORT=2222
      - SSHUSER=Dfox
      - BASE=/ssh
    networks:
      - webssh_network
    expose:
      - 3000
    restart: unless-stopped

networks:
  webssh_network:
```
> docker-compose.yml:
```yml
# config...
networks:
      - webssh_network
# config...
include:
  - ssh.yml
``` 
> nginx.conf:
```nginx
location /ssh {
      proxy_pass http://wetty:3000/ssh;
    }
```

# About:
A docker network with:   
[wetty](https://github.com/butlerx/wetty) as the terminal,  
[openssh](https://github.com/linuxserver/docker-openssh-server) for the ssh server,     

# Why tho?  
I wanted to be able to ssh into my raspberry pi using my phone so I did this!   
I looked at guacamole at first but the official image isn't supported for arm64 :(  
(I know there are alternatives but I only wanted ssh anyways so)
# Note:
This is an ssh client but it is not a direct access into the ssh of the host machine.  
To access the host machine you still need to have ssh setup on the host and run ```ssh user@hostmachine```  

# Sources:
I based this project on the following sources:  
(I'm just experimenting here so please check them out they were a huuuuge help)  
[how-to-set-up-web-based-ssh](https://linuxiac.com/how-to-set-up-web-based-ssh/) (they use caddy instead of nginx)  
[how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-20-04-1](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-20-04-1)  
[reverse-proxy-nginx-docker-compose](https://weberdominik.com/blog/reverse-proxy-nginx-docker-compose)  
[Run WeTTY behind nginx](https://butlerx.github.io/wetty/nginx#run-wetty-behind-nginx)  
as well as countless stack overflow threads  

# Access:
Nginx is open on port 443 and the ssh client can be accessed using https://hostname/ssh  
(in my case it was https://raspi.local/ssh because that's what my server's hostname was)  
the user is Dfox (because that meeeee)  
and the password is just password  
(both username and password can be easily changed in the docker file btw)