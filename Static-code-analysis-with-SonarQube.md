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

## 2. Install SonarScanner for .NET
```
$dotnet tool install --global dotnet-sonarscanner
```


## 3. Scan .NET solution
* web
* api
```
$dotnet sonarscanner begin /k:"demo" /d:sonar.host.url="http://159.223.93.73:9000"  /d:sonar.token="sqa_c8209f671a2098c316ce9f093ebabbdf2db9099d"

$dotnet build

$dotnet sonarscanner end /d:sonar.token="sqa_c8209f671a2098c316ce9f093ebabbdf2db9099d"
```