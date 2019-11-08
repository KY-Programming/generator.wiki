# OpenApi / Swagger

## Read
Reads the meta informations from an OpenApi or Swagger document
```json
{
  "version": 2,
  "generate": [
    {
      "read": "openApi",
      "url": "http://localhost:5000/v2/swagger.json",
      "namespace": "KY.Generator.Examples.OpenApi"
    }
  ]
}
```
Can be written via [Angular](https://github.com/KY-Programming/generator/wiki/v2:-Angular#write) or [Core](https://github.com/KY-Programming/generator/wiki/v2:-Core#write)