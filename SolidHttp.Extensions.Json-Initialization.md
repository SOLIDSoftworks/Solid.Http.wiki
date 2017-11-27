## Initialization
SolidHttp is designed to work with the Startup class and IServiceCollection.

### Basic initialization
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services
                .AddSolidHttpCore()
                .AddJson();
        }
    }

### Intermediate initialization
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            var settings = new JsonSerializerSettings();
            // set custom serializer settings
            services
                .AddSolidHttpCore()
                .AddJson(settings);
        }
    }