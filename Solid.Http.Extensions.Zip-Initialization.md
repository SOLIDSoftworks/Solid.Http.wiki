## Initialization
Solid.Http.Extensions.Zip is designed to work with Solid.Http and Solid.Http.Core.

### With Solid.Http.Core
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddSolidHttpCore(builder => builder.AddZip());
    }
}
```
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddSolidHttpCore(builder => 
            builder.AddZip(ZipArchiveMode.Update, "binary/octet-stream", "application/octet-stream"));
    }
}
```

### With Solid.Http
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddSolidHttpCore(builder => builder.AddZip());
    }
}
```
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddSolidHttp(builder => 
            builder.AddZip(ZipArchiveMode.Update, "binary/octet-stream", "application/octet-stream"));
    }
}
```