## Initialization
SolidHttp is designed to work with the Startup class and IServiceCollection.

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