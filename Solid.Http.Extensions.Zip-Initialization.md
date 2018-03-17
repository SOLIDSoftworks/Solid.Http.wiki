## Initialization
Solid.Http.Extensions.Zip is designed to work with Solid.Http and Solid.Http.Core.

### With Solid.Http.Core
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttpCore()
            .AddZip(ZipArchiveMode.Update);
    }
}
```

### With Solid.Http
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttp()
            .AddZip(ZipArchiveMode.Update);
    }
}
```