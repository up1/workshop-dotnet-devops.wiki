# API testing with Postman


## 1. Create folder api-test

File `Dockerfile`
```
FROM postman/newman:alpine
COPY *.json /etc/newman
WORKDIR /etc/newman
CMD ["run", "api.postman_collection.json", "-r", "cli,junit"]
```

## 2. Edit file `docker-compose.yml`
```
services:

  api-test:
    build:
      context: ./api-test
      dockerfile: Dockerfile
```

## 3. Run test
```
$docker compose up api-test --build
```