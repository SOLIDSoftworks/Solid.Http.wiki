## Adding json content to the request
Adding xml serialized content to the request can be done as follows
```csharp
var client = context.RequestServices.GetRequiredService<ISolidHttpClientFactory>().CreateWithBaseAddress("http://SomeBaseUri");
var obj = new ObjectToSerialize();
var response = await client
    .PostAsync("some/path/that/accepts/xml/post", cancellationToken)
    .WithXmlContent(obj)
```

## Deserializing json response content
Getting serialized xml to objects can be done as follows
```csharp
var client = context.RequestServices.GetRequiredService<ISolidHttpClientFactory>().CreateWithBaseAddress("http://SomeBaseUri");
var serializedObject = await client
    .GetAsync("some/path/that/returns/xml/that/can/be/serialized/to/ObjectToSerialize", cancellationToken)
    .WithHeader("Accept", new string[] { "application/xml" })
    .As<ObjectToSerialize>();*/
```
```csharp
var client = context.RequestServices.GetRequiredService<ISolidHttpClientFactory>().CreateWithBaseAddress("http://SomeBaseUri");
var serializedObject = await client
    .GetAsync("some/path/that/returns/xml/that/can/be/serialized/to/array/of/ObjectToSerialize", cancellationToken)
    .WithHeader("Accept", new string[] { "application/xml" })
    .AsMany<ObjectToSerialize>();*/
```