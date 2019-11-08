# Watchdog
Pauses the generation until a web request responses. 

In this example the generator is started in the postbuild event from a ASP.NET Core solution and is suspended until the oData metadata is available.
```
$ KY.Generator.exe watchdog -delay=500 -sleep=150 -url=http://localhost:5000/odata/$metadata -async -command=run -run-path="$(SolutionDir)generator.json" -run-output="$(SolutionDir)ClientApp"
```