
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
            .AddSolidHttpCore()
            .AddSolidHttpCoreOptions(options =>
            {
                options.Events.OnRequestCreated += (sender, args) =>
                {
                    args.Request.WithHeader("x-default-header", "default");
                };
            });
    }
}
```
### Manual initialization
```csharp
public ISolidHttpClientFactory Initialize()
{
    return new SolidHttpCoreBuilder()
        .AddSolidHttpCoreOptions(options =>
        {
            options.Events.OnRequestCreated += (sender, args) =>
            {
                args.Request.WithHeader("x-default-header", "default");
            };
        })
        .Build();
}
```
### Custom HttpClientFactory
```csharp
public class NoCookieHttpClientFactory : IHttpClientFactory
{
    public HttpClient Create()
    {
        var handler = new HttpClientHandler() { UseCookies = false };
        return new HttpClient(handler);
    }
}
```
```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddSolidHttpCore<NoCookieHttpClientFactory>();
    }
}
```