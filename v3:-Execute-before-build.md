Requires at least ```v3.2```

All commands are always executed after build. When you need a command to be run before build (e.g. the build will fail without the generated code), you can simply set ```beforeBuild``` to true.

```json
{
  "version": 2,
  "generate": [
    [
      {
        "write": "demo",
        "beforeBuild": true
      }
    ]
  ]
}
```

These commands are only run before build and will be ignored after build run