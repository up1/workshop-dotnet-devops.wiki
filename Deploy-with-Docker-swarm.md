# Deploy with Docker swarm
* https://docs.docker.com/engine/swarm/

## 1. Push images to Container registry

File `docker-compose.yml`
```
services:
  api:
    image: somkiat/api:1.0
    build:
      context: .
      dockerfile: ./api/Dockerfile
    ports:
      - "5000:8080"

  web:
    image: somkiat/web:1.0
    build:
      context: .
      dockerfile: ./web/Dockerfile
    ports:
      - "5001:8080"

  nginx:
    image: somkiat/nginx:1.0
    build:
      context: ./nginx
      dockerfile: Dockerfile
    ports:
      - "8000:80"
```

Build and push
```
$docker compose build
$docker compose push
```

## 2. Create swarm mode
```
$docker swarm init
$docker node ls
```

## 3. Deploy with docker compose file

File `docker-compose-deploy.yml`
```
services:
  api:
    image: somkiat/api:1.0
      
  web:
    image: somkiat/web:1.0

  nginx:
    image: nginx:1.29.1
    ports:
      - "8000:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf
```

Run
```
$docker stack deploy --compose-file docker-compose-deploy.yml stackdemo
$docker stack services stackdemo
```

Access to web
* http://localhost:8000

## 4. Scaling
```
$docker service scale nginx=3

$docker service ls
$docker service ls --filter name=nginx
```