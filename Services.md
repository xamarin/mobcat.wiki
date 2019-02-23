# BaseHttpService
This class can be used to abstract away Http requests to an endpoint.

## Deserialization
The `MobCat.Core` library provides a primitive Json serialize/deserialize mechanism. This implementation may quickly fall short of your needs. In that case, the `MobCat.Core.Json` library provides an implementation backed by Json.Net. 

This can be used by installing `MobCat.Core.Json` and registering the `JsonNetSerializer`. For example:
``` csharp
ServiceContainer.Register<ISerializer<string>>(() => new JsonNetSerializer());
```

Additional performance gain can come from deserializing objects directly from a `Stream`. Again, the `MobCat.Core.Json` library can help here with the `JsonNetStreamSerializer` which supports serializing & deserializing objects directly from a stream. For example:
``` csharp
ServiceContainer.Register<IStreamSerializer>(() => new JsonNetStreamSerializer());
```

## Debugging
If you run into issues with the Http messages and responses being sent and received, the `BaseHttpService` provides a couple of callbacks that can be especially useful. 

1. `HttpRequestMessageSent` allows inspection of the `HttpRequestMessage` that is being sent from the service. 
2. `HttpResponseMessageReceived` allows inspection of the `HttpResponseMessage` received by the service. Note: this is the raw response, there is no deserialization done at this point.

An Example:
``` csharp
var service = new MyHttpService();

#if DEBUG
service.HttpRequestMessageSent += request => Debug.WriteLine(request);
service.HttpResponseMessageReceived += response => Debug.WriteLine(response);
#endif
```