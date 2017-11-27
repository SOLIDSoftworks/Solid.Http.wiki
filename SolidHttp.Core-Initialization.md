
## Initialization
SolidHttp is designed to work with the Startup class and IServiceCollection.

### Basic initialization
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddSolidHttpCore();
        }
    }

### Intermediate initialization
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

### Manual initialization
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