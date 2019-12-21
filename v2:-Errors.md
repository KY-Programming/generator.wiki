# Errors

## MSB3073: The command "..." exited with code 3.
```
error MSB3073: The command "C:\Examples\packages\ky.generator.cli.3.0.0\tools\KY.Generator.exe" "C:\Examples\generator.json" "C:\Examples\\" msbuild" exited with code 3.
```
Probably you have installed the KY.Generator.CLI into a .net Core project or the KY.Generator.CLI.Core in a .net Framework project.

## Error: 'C:\Examples\generator.json' not found
Ensure you have a generator.json in your project root. Each project using a generator needs to have a generator.json

## Error: No reader for version X found
You have specified a invalid version in your generator.json > version property