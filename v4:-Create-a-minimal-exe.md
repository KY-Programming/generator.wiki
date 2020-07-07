Create a console application

Install KY.Generator.Core nuget package

Program.cs
```
using System;
using KY.Core;

namespace KY.Generator
{
    class Program
    {
        static void Main(string[] args)
        {
            Generator.InitializeLogger(args);

            bool success = Generator.Initialize()
                                    .SetParameters(args)
                                    .Run();
            if (!success)
            {
                Environment.ExitCode = 1;
            }
        }
    }
}

```