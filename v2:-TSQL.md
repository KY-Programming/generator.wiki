# TSQL

## Read
```json
{
  "read": "tsql",
  "connection": "Server=ky-database;Database=test;User Id=myUser;Password=myPassword",
  "schema": "test",
  "namespace": "KY.Generator.Test.Models",
  "entities": [
    {
      "table": "User"
    }
  ]
}
```

## Examples
### Generate C# class from a MSSQL database
```json
{
  "version": 2,
  "generate": [
    {
      "read": "tsql",
      "connection": "Server=ky-database;Database=test;User Id=myUser;Password=myPassword",
      "schema": "test",
      "namespace": "KY.Generator.Test.Models",
      "entities": [
        {
          "table": "User"
        }
      ]
    },
    {
      "write": "model",
      "language": "csharp"
    }
  ]
}
```