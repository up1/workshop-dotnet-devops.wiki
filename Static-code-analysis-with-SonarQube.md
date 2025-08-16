# Static code analysis with [SonarQube](https://www.sonarsource.com/products/sonarqube/)

## 1. Install SonarQube server with Docker
* https://hub.docker.com/_/sonarqube
```
$sysctl -w vm.max_map_count=524288
$sysctl -w fs.file-max=131072
$ulimit -n 131072
$ulimit -u 8192

$docker container run -d -p 9000:9000 sonarqube:community
```

## 1. Scan API


## 2. Scan Web