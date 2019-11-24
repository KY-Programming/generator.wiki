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
A reader reads some information into transfer objects for the writer. You can create your own transfer objects (implement ITransferObject) or you can use the one from [Core](https://github.com/KY-Programming/generator/tree/master/Core/Transfer).

- Create a class DemoReader (in Readers directory)
- Implement ITransferReader (KY.Generator.Transfer.Readers)
- Implement Read method (see next lines)
- Cast configurationBase to DemoReadConfiguration

The Read(...) method is your entry point. It will be called, if an reader with your name is defined in json. The transferObjects contains all already read results. Add your result there.

To register your reader, modify your DemoModule like this:

```c#
public override void Initialize()
{
    base.Initialize();
    this.DependencyResolver.Get<ReaderConfigurationMapping>().Map<DemoReadConfiguration, DemoReader>("demo");
}
```

For more details see [CreateModule example](https://github.com/KY-Programming/generator/tree/master/Examples/Core)

## Create a Writer
A writer writes data to the file system.

- Create a class DemoWriter (in Writers directory)
- Implement ITransferWriter (KY.Generator.Transfer.Writers)
- Implement Write method (see next lines)
- Cast configurationBase to DemoWriteConfiguration

The Write(...) method is your entry point, It will be called, if an writer with your name is defined in json. The transferObjects contains all results from all readers.

To register your writer, modify your DemoModule like this:

```c#
public override void Initialize()
{
    base.Initialize();
    this.DependencyResolver.Get<WriterConfigurationMapping>().Map<DemoWriteConfiguration, DemoWriter>("demo");
}
```

For more details see [CreateModule example](https://github.com/KY-Programming/generator/tree/master/Examples/Core)

## Use your Module
To use your new module, install the generator like described [in our Setup Guide](https://github.com/KY-Programming/generator/wiki/v2:-Setup-for-Visual-Studio). After that, add a load statement to your generator.json
```json
{
  "version": 2,
  "load": [
    "..\\CreateModule\\bin\\Debug\\netstandard2.0\\CreateModule.dll"
  ],
  "generate": [...]
}
```
For more details see [CreateModule example](https://github.com/KY-Programming/generator/tree/master/Examples/Core)