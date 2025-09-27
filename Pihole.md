# Pihole
> Defined in pihole.yml:
```yml
# More info at https://github.com/pi-hole/docker-pi-hole/ and https://docs.pi-hole.net/
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      - 53:53/tcp
      - 53:53/udp
    expose:
      - 80/tcp
    environment:
      TZ: "US/Central"
      FTLCONF_webserver_api_password: "password"
    volumes:
      # For persisting Pi-hole's databases and common configuration file
      - "./etc-pihole:/etc/pihole"
    cap_add:
      # See https://github.com/pi-hole/docker-pi-hole#note-on-capabilities
      - NET_ADMIN
    restart: unless-stopped
    networks:
      - pihole_network

networks:
  pihole_network:
```
> docker-compose.yml:
```yml
# config...
networks:
      - pihole_network
# config...
include:
  - pihole.yml
```
> nginx.conf:
```nginx
location /admin/ {
      proxy_pass http://pihole:80/admin/;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_hide_header X-Frame-Options;
      proxy_set_header X-Frame-Options "SAMEORIGIN";
      proxy_read_timeout 90;

      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
    }

    location /api/ {
      proxy_pass http://pihole:80/api/;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_hide_header X-Frame-Options;
      proxy_set_header X-Frame-Options "SAMEORIGIN";
      proxy_read_timeout 90;
    }
```
# About:
Network-wide ad blocking via your own Linux hardware:   
[pihole](https://hub.docker.com/r/pihole/pihole)     

# Why tho?  
I just wanted to know more about how dns works :p  
Also fuck ads ig idk

# Sources:
I based this project on the following sources:  
[pihole docker hub page](https://hub.docker.com/r/pihole/pihole)    
[reddit](https://www.reddit.com/r/pihole/comments/7n87y6/figured_out_how_to_use_pihole_in_a_nginx_reverse/)
# Access:
I couldn't for the life of me figure out how to chnage the admin panel access to anything other than http://(server ip)/admin :p  
Just use the servers ip as the dns server on your device (port 53 is exposed)  
I eventually changed this using local dns  