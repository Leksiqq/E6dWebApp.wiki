**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Demo: UnitTesting

This demo solution includes two projects:
- `Server` is the web application we want to test,
- `TestApplication` - appropriate unit tests.

## `Server`
You can install it [here](../releases/download/v1.1.0/Server-1.1.0-7z.exe): extract the archive and run `Net.Leksi.E6dWebApp.Demo.UnitTesting.Server.exe`.

Sources are [here](../tree/master/Demo/UnitTesting/Server)

It does not know that he will be tested and _almost_ is not designed for this. _Almost_ means two things.
1. This application must have methods corresponding to the `Action<WebApplicationBuilder>` and `Action<WebApplication>` delegates within which all configuration must take place.
2. conditional _data sources_ must be available through dependency injection via interfaces.

The project contains the following classes and interfaces:
- [Server](../blob/master/Demo/UnitTesting/Server/Server.cs) is a configurator class corresponding to constraint 1 above.
- [IStringProvider](../blob/master/Demo/UnitTesting/Server/IStringProvider.cs) - data access interface. In our case, describes the only method `string? Get(int id)`, should take a string somewhere by number, and when going beyond some boundaries, return `null`.
- [StringProvider](../blob/master/Demo/UnitTesting/Server/StringProvider.cs) - concrete implementation of ` IStringProvider `. For our demo case, returns a random string.
- [Controllers.HomeController](../blob/master/Demo/UnitTesting/Server/Controllers/HomeController.cs) - a controller with a single method that receives a string from the provider and, according to our expectations, writes it to the response stream in reverse order, and if the string is not found, returns the code `404 NotFound`.
- [Program](../blob/master/Demo/UnitTesting/Server/Program.cs) - top-level statements that start the application.

We can start the server and make requests:
![Browser](11.png)
![Browser](12.png)

Now we would like to create a project with unit tests to make sure that these are indeed inverted strings.

## `TestApplication`
Sources are [here](../tree/master/Demo/UnitTesting/TestApplication)

Let's start with how to create a test project. If you select a NUnit project when creating a project, it will be quite difficult to make it an ASP.NET project. So let's go the easy way. Let's create a project using the template **Empty ASP.Net Core Template**, and then assign it as a console application and add **nuget** packages: `Microsoft.NET.Test.Sdk`, `NUnit`, `NUnit3TestAdapter`. The `Program.cs` file created automatically is deleted.

Our project contains the following classes:
- [Tests](../blob/master/Demo/UnitTesting/TestApplication/Tests.cs) - the class of the actual tests, as it should be in NUnit, at the same time it is an extension of the [Runner](Runner-ru) class.
- [MockStringProvider](../blob/master/Demo/UnitTesting/TestApplication/MockStringProvider.cs) - auxiliary class - interface implementation [IStringProvider](../blob/master/Demo/UnitTesting/Server/IStringProvider.cs), with which we will replace the real provider.

All the logic is visible in the source code, in short:
- we pass to `MockStringProvider` a number of checked pairs of straight and inverted strings
````
     private readonly Dictionary<string, string> _pattern = new()
     {
         {  "arozaupalanalapuazora", "arozaupalanalapuazora" },
         { "12345", "54321" },
     };
     private readonly MockStringProvider _stringProvider;

     public Test()
     {
         _stringProvider = new()
         {
             Strings = _pattern.Keys.ToList(),
         };
     }

````
- when configuring `WebApplicationBuilder`, we replace the used implementation of ` IStringProvider `
````
     protected override void ConfigureBuilder(WebApplicationBuilder builder)
     {
         // add the server assembly as part of our embedded web server
         IMvcBuilder mvcBuilder = builder.Services.AddControllersWithViews();
         mvcBuilder.AddApplicationPart(typeof(Server).Assembly);

         _server.ConfigureBuilder(builder);

         // replace implementation
         builder.Services.RemoveAll<IStringProvider>();
         builder.Services.AddSingleton<IStringProvider>(_stringProvider);
     }

````
- check that the server really inverts the strings
````
    [Test]
     public void TestIfReverse()
     {
         for (int i = 0; i < _pattern.Count; ++i)
         {
             string response = _connector.Get($"/{i}").ReadToEnd();
             Assert.AreEqual(response, _pattern[_stringProvider.Strings[i]]);
         }
     }
````
- check that the code `404 Not Found` is actually returned outside the range of values
````
     [Test]
     public void TestIfOutOfOrder()
     {
         int[] badIds = new int[] { -20, _pattern.Count, _pattern.Count + 50};
         for (int i = 0; i < badIds.Length; ++i)
         {
             AggregateException? aex = Assert.Throws<AggregateException>(() => _connector.Get($"/{badIds[i]}"));
             Assert.IsInstanceOf<HttpRequestException>(aex!.InnerExceptions[0], "Response status code does not indicate success: 404 (Not Found).");
         }
     }
````

We find our tests in the **Test Explorer**, run it, it really inverts!
![Test Explorer](13.png)


**Before:** ([Demo:InterfaceImplementer](Demo-InterfaceImplementer-en)) **Start:**([Overview](Overview))