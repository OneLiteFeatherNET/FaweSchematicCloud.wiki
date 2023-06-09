Use this for setup your own instance of the schematic.cloud
```yml
services:
   schematic_web:
      image: intellectualsites/schematic-web:latest
      container_name: schematic_web
      restart: unless-stopped
      ports:
        - 3001:80
     depends:
        - arkitektonika
   arkitektonika:
      image: intellectualsites/arkitektonika:latest
      container_name: Arkitektonika
      restart: unless-stopped
      ports:
        -  3000:80
      volumes:
        - ./data:/app/data
      environment:
        - LOG_LEVEL=DEBUG
```