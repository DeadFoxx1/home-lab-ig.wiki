# Nginx
> Defined in docker-compose.yml:

```
name: reverse-proxy

# create proxy container
services:
  nginx:
    image: nginx:latest
    container_name: nginx-reverse-proxy
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl/nginx-selfsigned.crt:/etc/ssl/certs/nginx-selfsigned.crt
      - ./ssl/nginx-selfsigned.key:/etc/ssl/private/nginx-selfsigned.key
    ports:
      - 443:443
    # make sure to add the network for each service
    networks:
      - webssh_network

    restart: unless-stopped

# create services to go behind the proxy
include:
  - ssh.yml
```
> Configured in nginx.conf:
```
events {

}

http {
  client_max_body_size 20m;

  server {
    server_name localhost;
    listen 443 ssl;
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;

    location ^~ /ssh {
      proxy_pass http://wetty:3000/ssh;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_read_timeout 43200000;

      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header Host $http_host;
      proxy_set_header X-NginX-Proxy true;
    }
  }
}
```

# So what?
I don't really know what to put for this page so I'm just gonna go through the most notable parts of the docker compose file.  
(not meant to be a tutorial, but more me just writing down my though process)

# Volumes:
```
volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl/nginx-selfsigned.crt:/etc/ssl/certs/nginx-selfsigned.crt
      - ./ssl/nginx-selfsigned.key:/etc/ssl/private/nginx-selfsigned.key
```
This mounts the nginx config and self signed ssl certificates.
> todo: learn alternative for self signed ssl

# Networks:
```
networks:
      - webssh_network
```
This is what allows nginx to see the other services running and access them by container name such as ```http://wetty:3000/ssh``` where ```wetty``` is the name of a container.  
The network itself should be created in the service's docker compose file.

# Include:
```
include:
  - ssh.yml
```
Each service running behind the nginx proxy is defined in their own ```.yml``` file. They are [included](https://docs.docker.com/compose/how-tos/multiple-compose-files/include/) here