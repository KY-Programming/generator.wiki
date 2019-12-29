To execute an other configuration file add a execute action:

## Read
```json
{
  "execute": "generator",
  "file": "second-generator.json"
}
```
so you can run two different actions in separated process (like load a asp.net assembly and in second configuration a asp.net core assembly).
```json
{
  "version": 2,
  "generate": [
    [
      {
        "write": "demo"
      }
    ],
    [
      {
        "execute": "generator",
        "file": "second-generator.json"
      }
    ]
  ]
}
```