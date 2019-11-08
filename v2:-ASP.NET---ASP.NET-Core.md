# ASP.NET / ASP.NET Core

## Read
```json
{
  "read": "asp",
  "controller": {
    "assembly": "KY.Generator.Examples.AspDotNet.dll",
    "namespace": "KY.Generator.Examples.AspDotNet.Controllers",
    "name": "ValuesController"
  }
}
```
The assembly path can be relative to the configuration file, the output directory or the working directory from the generator executable

## Example
### Generate an Angular service from an ASP.NET controller (including all referenced models)
```json
{
  "version": 2,
  "generate": [
    {
      "read": "asp",
      "controller": {
        "assembly": "..\\..\\..\\..\\Examples\\AspDotNet\\WebApi\\bin\\KY.Generator.Examples.AspDotNet.dll",
        "namespace": "KY.Generator.Examples.AspDotNet.Controllers",
        "name": "ValuesController"
      }
    },
    {
      "write": "angular",
      "service": {
        "relativePath": "src/app/services",
        "name": "CustomValuesService",
        "httpClient": {
          "name": "CustomHttpClient",
          "import": "../../custom-http-client"
        }
      },
      "model": {
        "relativePath": "src/app/models",
        "propertiesToFields": true
      }
    }
  ]
}
```