# Configuration
The configuration is a normal json file.

```json
{
  "version": 2,
  "generate": [
    
  ]
}
```
It have to contain at least a `version` and a `generate` tag.

The `generate` tag contains a list of reader and/or writer elements, like this example to convert a json file to a c# class:

```json
{
  "version": 2,
  "generate": [
    {
      "read": "json",
      "source": "Resources/complex.json"
    },
    {
      "write": "model",
      "language": "csharp",
      "name": "Complex",
      "namespace": "KY.Generator.Examples.Json",
      "formatNames": true
    }
  ]
}
```

The order of the tags is very important. Because the readers and writers are executed in the order they are specified.

## Add a Reader
A reader tag always starts with the `read` tag, containing the name of the reader.
The other properties are specified by the possibilities of the reader.

```json
{
  "read": "reader-name",
  "reader-property": "with-value"
}
```

## Add a Writer
A writer tag always start with the `write` tag, containing the name of the writer.
The other properties are specified by the possibilities of the writer.

```json
{
  "write": "writer-name",
  "writer-property": "with-value"
}
```

## Further details
Each module contains multiple readers and writers, see the documentation of the modules for more details how to configure a reader or writer.

Many readers and writers can be combined. Like in the previous example a reader from the Json module and a writer from the Core module.

