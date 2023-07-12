# Класс Runner

Управляет конфигурацией, запуском и остановкой сервера, а также предоставляет авторизованный доступ к нему. 

### Методы

- `protected virtual void ConfigureBuilder(WebApplicationBuilder builder)` - при переопределении в наследующем классе выполняет необходимые действия с построителем веб-приложения.
- `protected virtual void ConfigureApplication(WebApplication app)` - при переопределении в наследующем классе выполняет необходимые действия для настройки конвейера HTTP и маршрутов.
- `protected virtual void OnException(Exception ex)` - при переопределении в наследующем классе выполняет необходимые действия при возникновении исключительной ситуации во время запроса к серверу.
- `public void Start()` - запускает сервер.
- `public IConnector GetConnector()` - возвращает объект [IConnector](IConnector-ru) для авторизованного осуществления запросов к серверу
- `public void Stop()` - останавливает сервер. Так как класс `Runner` реализует интерфейс `System.IDisposable`, то явный вызов необязателен, можно присвоить объект `Runner` с использованием ключевого слова `using`, и сервер будет остановлен при выходе за пределы области видимости.

### Пример

`Implementer.cs`:
````
public class Implementer: Runner
{
    ...
    public void Implement()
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
**Начало:** ([Обзор](Обзор)) **Дальше:** ([IConnector](IConnector-ru))