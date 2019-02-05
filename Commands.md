Commands are executed like this
```
KY.Generator.exe <command-name> -<parameter-name>=<parameter-value>
```

# Reflection
Command: _reflection_
## Parameters
Name | Value | Required | Description | Example
--- | --- | --- | --- | ---
assembly | string | yes | Absolute or relative path to the assembly that should be read | -assembly=Test.dll
namespace | string | yes | Full namespace of the type that should be read | -namespace=KY.Test
name | string | yes | Name of the type that should be read | -name=TestType
language | string | yes | Language to use for the output type<br> like: TypeScript or CSharp | -language=TypeScript
relativePath | string | no | Absolute or relative path to the output folder | -relativePath=Output
skipNamespace | bool | no | Forces that no namespace is used for the output class<br>Especially usefull for TS | -skipNamespace
propertiesToFields | bool | no | Converts all properties to public fields | -propertiesToFields
fieldsToProperties | bool | no | Converts all public fields to properties | -fieldsToProperties
formatNames | bool | no | Format class, properties or fields in lower camel case for TypeScript or in camel case for C# | -formatNames