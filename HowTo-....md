# Howto ...

## use it with ASP.NET Core
This is how [jochenjonc](https://github.com/jochenjonc) does it in a ASP.Net Core Web Api project, [tomek14](https://github.com/tomek14) contributed.

```C#
public class Startup
{
    // ...
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc(options =>
            {
                // Prevent the following exception: 'This method does not support GeometryCollection arguments'
                // See: https://github.com/npgsql/Npgsql.EntityFrameworkCore.PostgreSQL/issues/585
                options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(Point)));
                options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(LineString)));
                options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(MultiLineString)));
                // Addition from user tomek14
                options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(Feature)));
            })
            .AddJsonOptions(options =>
            {
                foreach (var converter in GeoJsonSerializer.Create(new GeometryFactory(new PrecisionModel(), 4326)).Converters)
                {
                    options.SerializerSettings.Converters.Add(converter);
                }
            })
            .SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
            // ...
        }
        // ...
    }
```
Derived from [Issue #5](https://github.com/NetTopologySuite/NetTopologySuite.IO.GeoJSON/issues/5)

