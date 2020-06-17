### System.Text.Json: ASP.NET Core MVC 3.0 or higher
In `ConfigureServices(IServiceCollection)`:
```csharp
services.AddControllers(options => { 
// Prevent the following exception: 'This method does not     support GeometryCollection arguments' 
// See: https://github.com/npgsql/Npgsql.EntityFrameworkCore.PostgreSQL/issues/585 
    options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(Point))); 
    options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(Coordinate))); 
    options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(LineString))); 
    options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(MultiLineString))); 
}).AddJsonOptions(options =>
{
    // this constructor is overloaded.  see other overloads for options.
    var geoJsonConverterFactory = new GeoJsonConverterFactory();
    options.JsonSerializerOptions.Converters.Add(geoJsonConverterFactory);
});
```

---
### Json.NET (Newtonsoft.Json): ASP.NET Core MVC 3.0 or higher
This is a solution that [HarelM](https://github.com/HarelM) and [Buzzology](https://github.com/Buzzology) contributed.

1. Add Newtonsoft.Json package reference   
   `<PackageReference Include="Microsoft.AspNetCore.Mvc.NewtonsoftJson" Version="3.0.0" />`
2. Add the following code to the `ConfigureServices(IServiceCollection)` function of your startup class.  
```C#
services.AddControllers(options => { 
// Prevent the following exception: 'This method does not     support GeometryCollection arguments' 
// See: https://github.com/npgsql/Npgsql.EntityFrameworkCore.PostgreSQL/issues/585 
    options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(Point))); 
    options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(Coordinate))); 
    options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(LineString))); 
    options.ModelMetadataDetailsProviders.Add(new SuppressChildValidationMetadataProvider(typeof(MultiLineString))); 
}).AddNewtonsoftJson(options => { 
    foreach (var converter in NetTopologySuite.IO.GeoJsonSerializer.Create(new GeometryFactory(new PrecisionModel(), 4326)).Converters) { 
        options.SerializerSettings.Converters.Add(converter); 
    } 
}).SetCompatibilityVersion(CompatibilityVersion.Version_3_0);
```

An example of the code in use can be seen in the [IsrealHikingMap](https://github.com/IsraelHikingMap/Site/blob/e38e4b47d333bb86168e02b2731d4b10556a6b43/IsraelHiking.Web/Startup.cs#L66L76) repository.

---
### Json.NET (Newtonsoft.Json): ASP.NET Core MVC 3.0 or higher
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

