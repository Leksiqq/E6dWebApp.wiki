# Демо: UnitTesting

Данное демонстрационное решение включает в себя два проекта:
- `Server` - веб-приложение, которое мы хотим тестировать,
- `TestApplication` - соответствующие юнит-тесты.

## `Server`

Установить его можно [отсюда](../releases/download/v1.1.2/Server-1.1.2-7z.exe): распакуйте архив и запустите `Net.Leksi.E6dWebApp.Demo.UnitTesting.Server.exe`.

Исходники лежат [здесь](../tree/master/Demo/UnitTesting/Server)


Не знает, что его будут тестировать и _почти_ никак под это не "заточен". _Почти_ означает два момента.
1. это приложение должно иметь методы соответствующие делегатам `Action<WebApplicationBuilder>` и `Action<WebApplication>` внутри которых должна происходить вся настройка.
2. условные _источники данных_ должны быть доступны через внедрение зависимости через интерфейсы.

Проект содержит следующие классы и интерфейсы:
- [Server](../blob/master/Demo/UnitTesting/Server/Server.cs) - класс-конфигуратор, соответствующий ограничению 1 выше.
- [IStringProvider](../blob/master/Demo/UnitTesting/Server/IStringProvider.cs) - интерфейс доступа к данным. В нашем случае описывает единственный метод `string? Get(int id)`, должен где-то по номеру брать строку, а при выходе за какие-то границы, возвращать `null`.
- [StringProvider](../blob/master/Demo/UnitTesting/Server/StringProvider.cs) - конкретная реализация `IStringProvider`. Для нашего демонстрационного случая возвращает случайную строку.
- [Controllers.HomeController](../blob/master/Demo/UnitTesting/Server/Controllers/HomeController.cs) - контроллер с единственным методом, который получает строку у провайдера и, по нашим ожиданиям, записывает её в поток ответа в обратном порядке, а если строка не найдена, возвращает код `404 NotFound`.
- [Program](../blob/master/Demo/UnitTesting/Server/Program.cs) - операторы верхнего уровня, запускающие приложение.

Мы можем запустить сервер и делать запросы:
![Браузер](11.png)
![Браузер](12.png)

Теперь мы хотели бы создать проект с юнит-тестами, чтобы быть уверенными, что это действительно инвертированные строки.

## `TestApplication`


Исходники лежат [здесь](../tree/master/Demo/UnitTesting/TestApplication)

Начнём с того, как создать тестовый проект. Если при создании проекта выбрать NUnit-проект, то будет довольно затруднительно сделать его проектом на платформе ASP.NET. Поэтому пойдём более лёгким путём. Создадим проект по шаблону **Пустой шаблон ASP.Net Core**, а затем назначим его консольным приложением и добавим **nuget**-пакеты: `Microsoft.NET.Test.Sdk`, `NUnit`, `NUnit3TestAdapter`. Файл `Program.cs`, созданный автоматически, удаляем. Также удаляем файл `appsettings.json`, чтобы использовался соответствующий файл тестируемого сервера.

Наш проект содержит следующие классы:
- [Tests](../blob/master/Demo/UnitTesting/TestApplication/Tests.cs) - класс собственно тестов, как это положено в NUnit, одновременно это расширение класса [Runner](Runner-ru).
- [MockStringProvider](../blob/master/Demo/UnitTesting/TestApplication/MockStringProvider.cs) - вспомогательный класс - реализация интерфейса [IStringProvider](../blob/master/Demo/UnitTesting/Server/IStringProvider.cs), которым мы будем подменять настоящий провайдер.

Вся логика видна в исходниках, вкратце:
- передаём в `MockStringProvider` некоторое количество проверенных пар прямых и инвертированных строк
````
    private readonly Dictionary<string, string> _pattern = new()
    {
        { "arozaupalanalapuazora", "arozaupalanalapuazora" },
        { "12345", "54321" },
    };
    private readonly MockStringProvider _stringProvider;

    public Tests()
    {
        _stringProvider = new()
        {
            Strings = _pattern.Keys.ToList(),
        };
    }

````
- заменяем при конфигурации `WebApplicationBuilder` использованную реализацию `IStringProvider`
````
    protected override void ConfigureBuilder(WebApplicationBuilder builder)
    {
        // добавляем сборку сервера как часть нашего встроенного веб-сервера
        IMvcBuilder mvcBuilder = builder.Services.AddMvc();
        mvcBuilder.AddApplicationPart(typeof(Server).Assembly);

        _server.ConfigureBuilder(builder);

        // заменяем реализацию
        builder.Services.RemoveAll<IStringProvider>();
        builder.Services.AddSingleton<IStringProvider>(_stringProvider);
    }

````
- проверяем, что сервер действительно инвертирует строки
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
- проверяем, что вне диапазона значений действительно возвращается код `404 Not Found`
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

Находим наши тесты в **Обозревателе тестов**, запускаем, действительно, инвертирует!
![Обозреватель тестов](13.png)


**Раньше:** ([Демо:InterfaceImplementer](Демо-InterfaceImplementer-ru)) **Начало:**([Обзор](Обзор))