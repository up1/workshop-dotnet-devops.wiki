# Dependency Tracking
* https://dependencytrack.org/


## 1. Install Dependency Track Server
* Required RAM 8+GB
```
$curl -LO https://dependencytrack.org/docker-compose.yml
$docker-compose up -d
```

## 2. Generate SBOM file from .NET project
* [sbom-tool](https://github.com/microsoft/sbom-tool)
* [cyclonedx-dotnet](https://github.com/CycloneDX/cyclonedx-dotnet)

```
$dotnet tool install --global CycloneDX
$dotnet CycloneDX --version
```

Generate SBOM for solution
```
$dotnet CycloneDX DemoSolution.sln -o ./sbom
```




## Reference websites
* https://devblogs.microsoft.com/engineering-at-microsoft/microsoft-open-sources-software-bill-of-materials-sbom-generation-tool/