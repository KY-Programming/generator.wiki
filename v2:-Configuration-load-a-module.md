# Load a Module

Each CLI package contains a specific set of already loaded modules (like the Full package contains all modules and the Minimal package contains only the Core and Watchdog module).
To load additional modules, you can add a `load` tag to the configuration root. Specify the path as a list of strings.

```json
{
  "version": 2,
  "load": [
    "my-module.dll"
  ],
  "generate": []
}
```
The path can be the name of the assembly, the absolut or the relative path. Paths can be relative from the location of the generator executable or relative from the location of the configuration file.