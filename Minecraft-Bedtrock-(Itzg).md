# Minecraft
> Defined in minecraft.yml:
```yaml
name: minecraft

services:
  minecraft:
    container_name: minecraft
    image: itzg/minecraft-bedrock-server:latest
    stdin_open: true
    tty: true
    environment:
      EULA: "TRUE"
      LEVEL_NAME: "BEST ASS WORLD"
      CORRECT_PLAYER_MOVEMENT: "true"
      SERVER_AUTHORITATIVE_BLOCK_BREAKING: "true"
    volumes:
      - ./mcdata:/data
    expose:
      - 19132/udp
    networks:
      - minecraft_network
    restart: unless-stopped

networks:
  minecraft_network:
```
> docker-compose.yml:
```yml
# config...
networks:
      - minecraft_network
# config...
include:
  - minecraft.yml
```
> nginx.conf:
```nginx
stream {
  server {
    listen 19132 udp;
    proxy_pass minecraft:19132;
  }
}
```

# About:
Minecraft bedrock server using [itzg-minecraft-server](https://hub.docker.com/r/itzg/minecraft-bedrock-server)  

# Why tho?  
Because why would you pay for realms if it's only for your family and you only ever play it on your home network anyways?  
The pro is no one person has to be online for everyone on the network to be able to join at any time.  
Also allows for easier use of 3rd party add-ons on something like the Nintendo [switch](https://github.com/Pugmatt/BedrockConnect).
# Sources:
[EULA](https://www.minecraft.net/en-us/usage-guidelines) which this config automatically agrees to (don't sue me plz)  
[itzg-minecraft-bedrock](https://hub.docker.com/r/itzg/minecraft-bedrock-server) docker hub page  
[server properties](https://minecraft.fandom.com/wiki/Server.properties#Bedrock_Edition_3) for more config

# Access:
Just type in the host name or IP of the server you run this lab on and nginx should proxy the default port (19132/udp) appropriately.   