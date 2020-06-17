The package: https://www.nuget.org/packages/NetTopologySuite.IO.GeoJSON4STJ

# Basic usage in `Startup.ConfigureServices`
```csharp
services
	.AddControllers(options =>
	{
		/* ... */
	})
	/* ... */
	.AddJsonOptions(options =>
    {
        // this constructor is overloaded.  see other overloads for options.
        var geoJsonConverterFactory = new GeoJsonConverterFactory();
        options.JsonSerializerOptions.Converters.Add(geoJsonConverterFactory);
    });
```