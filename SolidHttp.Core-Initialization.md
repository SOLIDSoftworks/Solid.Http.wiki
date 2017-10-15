
## Initialization
SolidHttp is designed to work with the Startup class and IServiceCollection.

### Basic initialization
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddSolidHttp();
        }
    }

### Intermediate initialization
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services
                .AddSolidHttp()
                .Configure(options =>
                {
                    options.Events.OnRequestCreated += (sender, args) =>
                    {
                        args.Request.WithHeader("x-default-header", "default");
                    };
                });
        }
    }

### Manual initialization
    public ISolidHttpClientFactory Initialize()
    {
        var builder = new SolidHttpClientFactoryBuilder();
        return builder.Build();
    }