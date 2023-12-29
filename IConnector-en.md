**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# IConnector interface

The interface of the object provided by [Runner](Runner-ru) through which authorized requests to the server are made. _Authorized_ in this context means the following. Although the server listens on a randomly assigned TCP port, it can only be accessed using the `IConnector` object, or using a web browser via a special link created using the `IConnector` object (see below). For other requests, the server will return a `403 Forbidden` code.

### Properties
- `bool IsConnected { get; }` - informs if the connector is connected to the server.
- `bool RedirectConsoleOut { get; set; }` - specifies whether console output from the request handler should be redirected. If set to `true`, calls to `Console.Write(...)` and `Console.WriteLine(...)` will be printed to the running application's console, otherwise not. By default, the specified redirection is disabled.
### Methods

- `TextReader Get(string path, object? parameter = null, Action<HttpContext>? onRequest = null)` - makes a `GET` request to the server along the `path` route with optional parameters: a `parameter` object that can be used on the server side during request processing: 
````
object? userParameter = context.RequestServices.GetRequiredService<RequestParameter>().Parameter;
````
and the `onRequest` delegate, which is called just before the request is processed by the built-in server, accepts the request context.
- `HttpResponseMessage Send(HttpRequestMessage request, object? parameter = null, Action<HttpContext>? onRequest = null)` - same as `HttpResponseMessage Send(HttpRequestMessage request)` method of `System.Net.Http.HttpClient` class, except that same as above, you can pass a custom `parameter` object and an `onRequest` delegate.
- `string GetLink(string path, object? parameter = null, Action<HttpContext>? onRequest = null)` - returns an authorized link for access via the `path` route without the help of a connector, for example, by a regular web browser. It is important that the access tool must support the handling of _cookie_ and the `307 Temporary Redirect` response code! Just as above, you can pass a custom `parameter` object, which is also available on the server (with the difference that it is available throughout the session during any request, if it is in scope on the side that made the call to `GetLink(. ..)`) and an `onRequest` delegate that is executed throughout the session before each request.
- `void ClearLink(string link)` - terminates access to the specified link, previously created by calling the `GetLink(...)` method and frees the memory used for this.

**Before:** ([Runner](Runner-en)) **Start:**([Overview](Overview)) **Next:**([RequestParameter](RequestParameter-en))