# Read a cookie from a url
Executes a http request to the configured url and extracts the cookie by name.
```json
{
  "version": 2,
  "generate": [
    {
      "read": "cookie",
      "name": "auth-cookie",
      "url": "http://login.ky-programming.de?user=test&password=test"
    }
  ]
}
```

# Set a cookie
```json
{
  "version": 2,
  "generate": [
    {
      "read": "cookie",
      "name": "auth-cookie",
      "value": "asdflasjifjsladjfailsjflidjsilfjalisdfljasljflisjdfjsa",
      "path": "/",
      "domain": "ky-programming.de"
    }
  ]
}
```

# Use the cookie
You can access the cookie by transfer objects (see [ODataReader.cs](https://github.com/KY-Programming/generator/blob/28df8bbe69ad01cf46618d52f668ee70e21a8252/OData/Readers/ODataReader.cs#L30))
```csharp
HttpWebRequest request = WebRequest.CreateHttp(configuration.Connection);
request.CookieContainer = new CookieContainer();
transferObjects.OfType<TransferObject<Cookie>>().ForEach(x => request.CookieContainer.Add(x.Value));
```