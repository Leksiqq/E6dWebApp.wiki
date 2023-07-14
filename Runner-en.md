**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Runner class

Manages the configuration, start and stop of the server, and provides authorized access to it.

### Methods

- `protected virtual void ConfigureBuilder(WebApplicationBuilder builder)` - when overridden in an inheriting class, performs the necessary actions with the web application builder.
- `protected virtual void ConfigureApplication(WebApplication app)` - when overridden in a derived class, performs the necessary steps to configure the HTTP pipeline and routes.
- `protected virtual void OnException(Exception ex)` - when overridden in an inheriting class, performs the necessary actions when an exception occurs during a request to the server.
- `public void Start()` - starts the server.
- `public IConnector GetConnector()` - returns the [IConnector](IConnector-ru) object for authorized requests to the server
- `public void Stop()` - stops the server. Since the `Runner` class implements the `System.IDisposable` interface, an explicit call is not necessary, you can assign a `Runner` object using the `using` keyword, and the server will be stopped when it goes out of scope.

### Example

`Implementer.cs`:
````
public class Implementer: Runner
{
     ...
     public void implement()
     {
         ...
         Start();

         IConnector connector = GetConnector();

         while(...)
         {
             string path = ...;
             GeneratingRequest request = ...;
             TextReader reader = connector.Get(path, request);
             string outputPath = Path.Combine(outputDirectory, $"{request.ResultName}.cs");
             File.WriteAllText(outputPath, reader.ReadToEnd());

         }
     }
     ...
     protected override void ConfigureBuilder(WebApplicationBuilder builder)
     {
         builder.Services.AddSingleton(this);
         builder.Services.AddRazorPages();
     }

     protected override void ConfigureApplication(WebApplication app)
     {
         app.MapRazorPages();
     }

}
````
`Program.cs`:
````
string baseDirectory = @"..\..\..\..";


using Implementer generator = new();
generator.Contract = typeof(ICatContract);
generator.ServerGeneratedDirectory = Path.Combine(baseDirectory, "ServerGenerated");
generator.ClientGeneratedDirectory = Path.Combine(baseDirectory, "ClientGenerated");
generator.Implement();
````
**Start:** ([Overview](Overview)) **Next:** ([IConnector](IConnector-en))