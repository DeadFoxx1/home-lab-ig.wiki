# Nginx
> Defined in docker-compose.yml:

```yml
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
      # additional networks...

    restart: unless-stopped

# create services to go behind the proxy
include:
  - ssh.yml
  # additional .yml...
```
> Configured in nginx.conf:
```nginx
events {

}

http {
  client_max_body_size 20m;

  server {
    server_name localhost;
    listen 443 ssl;
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;

    # additional config here...
  }
}
```

# So what?
I don't really know what to put for this page so I'm just gonna go through the most notable parts of the docker compose file.  
(not meant to be a tutorial, but more me just writing down my thought process)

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