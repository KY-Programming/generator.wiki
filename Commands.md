Commands are executed like this
```
KY.Generator.exe <command-name> -<parameter-name>=<parameter-value>
```

# Run
Run configuration from an file  
Command: _run_
## Parameters
Name | Value | Required | Description | Example
--- | --- | --- | --- | ---
path | string | yes | Absolute or relative path to file that should be executed | -path=C:\test\generator.json
output | string | yes | Absolute or relative path to the output folder | -output="C:\test\gen files" <br> -output=C:\test
configuration | string | no | Alternative to path. Pass the configuration that should be run | -configuration="{...}"

# Reflection
Extract a type and output them to C# or TypeScript  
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


# Watchdog
Suspend generation until a website is available or a file or directory exists 
Command: _watchdog_
## Parameters
Name | Value | Required | Description | Example
--- | --- | --- | --- | ---
url | string | (yes) | Wait until url return success http code (e.g. 200) | -url=http://localhost:8080
file | string | (yes) | Wait until file exists | -file=C:\test.txt
directory | string | (yes) | Wait until directory exists | -directory=C:\test
command | string | yes | Command to execute after wait | -command=run
timeout | timestamp | no | Wait at most 5 minutes. Cancel generation after timeout | -timeout=00:05:00
delay | timestamp | no | Wait 1 second before first request is started | -delay=00:00:01
sleep | timestamp | no | Sleep between each try | -sleep=00:00:0.1<br>-sleep=100
tries | number | no | Maximum tries before cancel generation (default: 0) | -tries=100
async | boolean | no | Forces the generator to run in separate process (e.g. after build) | -async
## Example
The following example will be executed in Visual Studio Post-Build event.  
It will open a new generator process (so the build can complete and the website can be started), and wait until the website is up. Then the configuration from the file will be executed
```
KY.Generator.exe watchdog -async -url=http://localhost:8080 -delay=00:00:10 -command=run -run-path=C:\test\generator.json -run-output=C:\test\output
```
To use it for an ASP.net Core project, you can use the launchSettings.json. To read from launchSettings the Post-build event looks like (maybe you have to change the version 0.9.3 to your current version)
```
"%USERPROFILE%\.nuget\packages\ky.generator.cli.standalone\0.9.3\tools\KY.Generator.exe" watchdog -async -launchSettings="$(ProjectDir)Properties\launchSettings.json" -delay=00:00:10 -command=run -run-path="$(ProjectDir)generator.json" -run-output="$(ProjectDir)ClientApp"
```

## Todo
File and directory watchdog not yet available