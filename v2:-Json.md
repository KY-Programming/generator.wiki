# Json
Generate a class from a json file

## Read
Reads the schema informations from a json object
```json
{
  "version": 2,
  "generate": [
    {
      "read": "json",
      "source": "./Resources/simple.json"
    }
  ]
}
```

## Write
### Write a model
Creates a C# or TypeScript POCO from the json meta informations
```json
{
  "version": 2,
  "generate": [
    {
      "read": "json",
      "source": "./Resources/simple.json"
    },
    {
      "write": "json",
      "language": "csharp",
      "object": {
        "name": "Simple",
        "namespace": "KY.Generator.Examples.Json",
        "formatNames": true
      }
    }
  ]
}
```
### Write a model with integrated reader
Set the withReader property to true, to create an integrated reader (looks like [this](https://github.com/KY-Programming/generator/blob/master/Json.Tests/Resources/SimpleWithReader.cs.result))
```json
{
  "version": 2,
  "generate": [
    {
      "read": "json",
      "source": "./Resources/simple.json"
    },
    {
      "write": "json",
      "language": "csharp",
      "object": {
        "name": "Simple",
        "namespace": "KY.Generator.Examples.Json",
        "formatNames": true,
        "withReader": true
      }
    }
  ]
}
```
### Write a model and a reader class
Set the reader property to at least a empty object, to create an reader (looks like [this](https://github.com/KY-Programming/generator/blob/master/Json.Tests/Resources/SimpleReader.cs.result))
```json
{
  "version": 2,
  "generate": [
    {
      "read": "json",
      "source": "./Resources/simple.json"
    },
    {
      "write": "json",
      "language": "csharp",
      "object": {
        "name": "Simple",
        "namespace": "KY.Generator.Examples.Json",
        "formatNames": true
      },
      "reader":  {} 
    }
  ]
}
```

Optionally override some parts of the reader
```json
...
"reader":  {
  "name": "CustomReader",
  "namespace": "KY.Generator.Examples.Json.Readers",
  "relativePath": "Readers",
  "formatNames": true
} 
```