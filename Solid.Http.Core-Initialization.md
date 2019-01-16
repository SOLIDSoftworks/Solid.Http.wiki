
## Initialization
SolidHttp is designed to work with the Startup class and IServiceCollection.

### Basic initialization
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddSolidHttpCore();
    }
}
```
### Intermediate initialization
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services
            .AddSolidHttpCore(builder =>
            {
                builder.OnRequestCreated((provider, request) =>
                {
                    request.WithHeader("x-default-header", "default");
                };
            });
    }
}
```