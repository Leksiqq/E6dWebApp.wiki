**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# IConnector interface

The interface of the object provided by [Runner](Runner-ru) through which authorized requests to the server are made. _Authorized_ in this context means the following. Although the server listens on a randomly assigned TCP port, it can only be accessed using the `IConnector` object, or using a web browser via a special link created using the `IConnector` object (see below). For other requests, the server will return a `403 Forbidden` code.

### Properties
- `bool IsConnected { get; }` - informs if the connector is connected to the server.

### Methods

- `TextReader Get(string path, object? parameter = null)` - makes a `GET` request to the server along the `path` route with an optional custom `parameter` object. The specified object can be used on the server side during request processing:
````
object? userParameter = context.RequestServices.GetRequiredService<RequestParameter>().Parameter;
````
- `HttpResponseMessage Send(HttpRequestMessage request, object? parameter = null)` - similar to the `HttpResponseMessage Send(HttpRequestMessage request)` method of the `System.Net.Http.HttpClient` class, in addition, the same as above, you can pass a custom object ` parameter`.
- `string GetLink(string path, object? parameter = null)` - returns an authorized link for access via the `path` route without the help of a connector, for example, with a regular web browser. It is important that the access tool must support the handling of _cookie_ and the `307 Temporary Redirect` response code! Just like above, you can pass a custom `parameter` object, which is also available on the server, with the difference that it is available throughout the session during any request, if it is in scope on the side that made the call to `GetLink(. ..)`.

**Before:** ([Runner](Runner-en)) **Start:**([Overview](Overview)) **Next:**([RequestParameter](RequestParameter-en))