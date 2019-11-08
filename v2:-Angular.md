# Angular

## Write
Requires at least one reader, like from a [ASP controller](https://github.com/KY-Programming/generator/wiki/v2:-ASP.NET---ASP.NET-Core#read) or [Reflection model](#TODO)
```json
{
  "write": "angular",
  "service": {
    "relativePath": "src/app/services"
  },
  "model": {
    "relativePath": "src/app/models",
    "propertiesToFields": true
  }
}
```

### Override Service Name

```json
...
{
  "write": "angular",
  "service": {
    "relativePath": "src/app/services",
    "name": "CustomValuesService"
  }
}
```

### Custom HttpClient
Use a custom http client instead the @angular/core/http HttpClient
```json
...
{
  "write": "angular",
  "service": {
    "relativePath": "src/app/services",
    "httpClient": {
      "name": "CustomHttpClient",
      "import": "../../custom-http-client"
    }
  }
}
```

## Example
### Generate a angular class from a C# class
```json
{
  "version": 2,
  "generate": [
    {
      "read": "reflection",
      "controller": {
        "assembly": "..\\..\\..\\..\\Examples\\AspDotNet\\WebApi\\bin\\KY.Generator.Examples.AspDotNet.dll",
        "namespace": "KY.Generator.Examples.AspDotNet.Models",
        "name": "User"
      }
    },
    {
      "write": "angular",
      "model": {
        "relativePath": "src/app/models",
        "propertiesToFields": true
      }
    }
  ]
}
```