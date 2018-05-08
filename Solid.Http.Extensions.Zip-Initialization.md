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
            .AddZip();
    }
}
```
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttpCore()
            .AddZip(
                ZipArchiveMode.Update,
                "binary/octet-stream",
                "application/octet-stream"
            );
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
            .AddZip();
    }
}
```
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttp()
            .AddZip(
                ZipArchiveMode.Update,
                "binary/octet-stream",
                "application/octet-stream"                
            );
    }
}
```