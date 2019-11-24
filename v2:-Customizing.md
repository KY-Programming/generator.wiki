# Customizing

## Create a Module
- Open Visual Studio and create a new .NET Standard Class Library
- Install Nuget package KY.Generator.Core
- Create a class DemoModule (in root directory)
- Derive from ModuleBase (KY.Core.Module)
- Override the Initialize() method

Register your custom actions in the Module.Initialize method. Use this.DependencyResolver to register or get instances of other reader, writers and helpers.

## Create a Configuration
- Create a class DemoReadConfiguration (in Configurations directory)
- Derive from ConfigurationBase (KY.Generator.Configurations)
- Add your properties

All your properties will be automatically read from json (case insensitive)
```json
{
  "read": "demo",
  "demoName": "helloWorld",
  "test1": true
}
```
```c#
public class DemoReadConfiguration : ConfigurationBase
{
    public string DemoName { get; set; }
    public bool Test1 { get; set; }
}
```

## Create a Reader
A reader reads some information into transfer objects for the writer. You can create your own transfer objects or you can use the one from [Core](https://github.com/KY-Programming/generator/tree/master/Core/Transfer).

- Create a class DemoReader (in Readers directory)
- Implement ITransferReader (KY.Generator.Transfer.Readers)
- Implement Read method (see next lines)
- Cast configurationBase to DemoReadConfiguration

The Read(...) method is your entry point. It will be called, if an reader with your name is defined. The transferObjects contains all already read results. Add your transfer object there.

For more details see [CreateModule example](https://github.com/KY-Programming/generator/tree/master/Examples/Core)


