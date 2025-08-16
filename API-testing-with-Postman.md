# API testing with Postman


## 1. Create folder api-test

File `Dockerfile`
```
FROM postman/newman:alpine
COPY *.json /etc/newman
WORKDIR /etc/newman
CMD ["run", "api.postman_collection.json", "-r", "cli,junit", "--reporter-junit-export", "reports/results-dotnet.xml"]
```

## 2. Edit file `docker-compose.yml`
```
services:

  api-test:
    build:
      context: ./api-test
      dockerfile: Dockerfile
    volumes:
      - ./api-test:/etc/newman
```

## 3. Run test
```
$docker compose up api-test --build
```