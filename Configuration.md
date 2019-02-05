# Common
todo

# Reflection
Extract an type an output them to C# or TypeScript

## Prerequisites
Requires an output Language e.g. TypeScript or CSharp  
Requires at least one  Refection/Type combination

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