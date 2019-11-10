# Overview

## Which package?
The entry point of the generator is one of our CLI packages.

### Default
The default package contains all features and requires several other packages.

For **.NET Framework** use the [KY.Generator.CLI](https://www.nuget.org/packages/KY.Generator.CLI/) ![](https://img.shields.io/nuget/v/KY.Generator.CLI.svg?style=flat)

For **.NET Core** use the [KY.Generator.CLI.Core](https://www.nuget.org/packages/KY.Generator.CLI.Core/) ![](https://img.shields.io/nuget/v/KY.Generator.CLI.Core.svg?style=flat)

### Lesser dependencies
If you do not need all features and want the possibility to include the features you need, you can use the Minimal packages. They contains only the at least required features and dependencies.

For **.NET Framework** use the [KY.Generator.CLI.Minimal](https://www.nuget.org/packages/KY.Generator.CLI.Minimal/) ![](https://img.shields.io/nuget/v/KY.Generator.CLI.Minimal.svg?style=flat)

For **.NET Core** use the [KY.Generator.CLI.Core.Minimal](https://www.nuget.org/packages/KY.Generator.CLI.Core.Minimal/) ![](https://img.shields.io/nuget/v/KY.Generator.CLI.Core.Minimal.svg?style=flat)

### Without dependencies
If you do not want any other dependency, use the Standalone packages. They contain all features but no other dependencies.

For **.NET Framework** use the [KY.Generator.CLI.Standalone](https://www.nuget.org/packages/KY.Generator.CLI.Standalone/) ![](https://img.shields.io/nuget/v/KY.Generator.CLI.Standalone.svg?style=flat)

For **.NET Core** use the [KY.Generator.CLI.Core.Standalone](https://www.nuget.org/packages/KY.Generator.CLI.Core.Standalone/) ![](https://img.shields.io/nuget/v/KY.Generator.CLI.Core.Standalone.svg?style=flat)

## Modules

TODO

## Commands

TODO

## Examples
[Generate angular service from ASP.NET Web Api controller](https://github.com/KY-Programming/generator/tree/master/Examples/AspDotNet/WebApi)

[Generate angular service from ASP.NET Core Api controller](https://github.com/KY-Programming/generator/tree/master/Examples/AspDotNet/CoreApi)

