# Language
The writers normally do not write code directly. They create templates that can be transferred to multiple languages.

The output language can be specified per writer tag:

```json
{
  "version": 2,
  "generate": [
    {
      "write": "model",
      "language": "csharp"
    }
  ]
}
```
or as default for all writers on the configuration root:
```json
{
  "version": 2,
  "language": "csharp",
  "generate": [
    {
      "write": "model",
    }
  ]
}
```

## C#
The name of the language is `csharp`.

## TypeScript
The name of the language is `typescript`.

## Custom Language
You can easily writer your own language or modify/extend existing languages. See the customizing  section