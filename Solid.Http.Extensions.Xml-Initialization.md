## Initialization
SolidHttp is designed to work with the Startup class and IServiceCollection.

### Basic initialization
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttpCore()
            .AddXml();
    }
}
```

### Intermediate initialization
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        var settings = new DataContractSerializerSettings();
        // set custom serializer settings
        services
            .AddSolidHttpCore()
            .AddXml(settings);
    }
}
```