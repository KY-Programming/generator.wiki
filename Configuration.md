# Common
todo

# Reflection
Extract a type and output them to C# or TypeScript

## Prerequisites
Requires an output Language e.g. TypeScript or CSharp  
Requires at least one Refection/Type combination

## Parameters
Name | Value | Required | Description
--- | --- | --- | ---
Assembly | string | yes | Absolute or relative path to the assembly that should be read
Namespace | string | yes | Full namespace of the type that should be read
Name | string | yes | Name of the type that should be read
Language | string | yes | Language to use for the output type<br> like: TypeScript or CSharp
RelativePath | string | no | Absolute or relative path to the output folder
SkipNamespace | bool | no | Forces that no namespace is used for the output class<br>Especially usefull for TS 
PropertiesToFields | bool | no | Converts all properties to public fields
FieldsToProperties | bool | no | Converts all public fields to properties
FormatNames | bool | no | Format class, properties or fields in lower camel case for TypeScript or in camel case for C#
FromAttributes | bool | no | **(>= v1.0)** Run trough all loaded assemblies and searches for types with Generate attribute. (If set to true, Assembly, Namespace and Name parameters are ignored)

## Example
Reads an assembly and output them to models folder  
```json
{
  "Language": "TypeScript",
  "Reflection": {
    "Type": {
      "Assembly": "..\\KY.Generator.Examples.Reflection\\bin\\Debug\\KY.Generator.Examples.Reflection.dll",
      "Namespace": "KY.Generator.Examples.Reflection",
      "Name": "ExampleType",
      "RelativePath": "models",
      "SkipNamespace": true 
    }
  }
}
```
[More examples are found here](https://github.com/KY-Programming/generator/tree/master/Examples/Reflection)

# Json
Create a class from a json file or request

## Prerequisites
Requires an output language e.g. TypeScript or CSharp  
Requires at least one Json entry with at least one ToObject definition

## Parameters
### ToObject
Name | Value | Required | Description
--- | --- | --- | ---
Source | string | yes | Absolute or relative path to json file
Namespace | string | yes | Only C# requires a namespace
Name | string | yes | Name of the new type (class name)
RelativePath | string | no | Relative path to output directory
FormatNames | bool | no | If set to true, all property, field and class names will be formatted by language style guide
WithReader | bool | no | If set to true, an Read method will be added to read the json from disk

### Reader
Name | Value | Required | Description
--- | --- | --- | ---
Namespace | string | yes | Only C# requires a namespace (default: namespace from ToObject)
Name | string | yes | Name of the new type (class name) (default: name from ToObject plus Reader)
RelativePath | string | no | Relative path to output directory (default: path from ToObject)

## Examples
```json
{
  "Language":  "Csharp",
  "Json": {
    "ToObject": {
      "Source":  "simple.json",
      "Namespace":  "KY.Generator.Examples.Json.Reader",
      "Name":  "SimpleWithReader",
      "FormatNames":  true,
      "WithReader":  true 
    }
  } 
}
```
[More examples are found here](https://github.com/KY-Programming/generator/tree/master/Examples/Json)

## Todo
Json request not yet available

