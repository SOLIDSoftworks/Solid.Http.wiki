## Initialization
Solid.Http.Extensions.Xml is designed to work with Solid.Http and Solid.Http.Core.

### Basic initialization with Solid.Http.Core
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

### Intermediate initialization with Solid.Http.Core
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

### Basic initialization with Solid.Http
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttp()
            .AddXml();
    }
}
```

### Intermediate initialization with Solid.Http
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        var settings = new DataContractSerializerSettings();
        // set custom serializer settings
        services
            .AddSolidHttp()
            .AddXml(settings);
    }
}
```