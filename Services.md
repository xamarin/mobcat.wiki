# BaseHttpService
This class can be used to abstract away Http requests to an endpoint.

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