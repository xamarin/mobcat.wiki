### BaseHttpService
This class can be used to abstract away Http requests to an endpoint. The **BaseHttpService** base class simplifies working with REST APIs in a reliable manner by encapsulating the [correct usage of HttpClient](https://aspnetmonsters.com/2016/08/2016-08-27-httpclientwrong/), handling common tasks such as serialization and implementing recommended [cloud design patterns](https://docs.microsoft.com/en-us/azure/architecture/patterns/) such as [retry](https://docs.microsoft.com/en-us/azure/architecture/patterns/retry) and [circuit breaker](https://docs.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker).

### Debugging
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

### Service Container
The MobCAT library includes a **ServiceContainer** class as a light-weight and simple mechanism for implementing the [service locator](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/ff648968(v=pandp.10)) IoC (Inversion of Control) design pattern. This enables both platform-specific and platform-agnostic components to be registered and subsequently resolved via a common interface within shared code. It also enables mock services to be registered for UI test or unit test purposes.

### Bootstrap
The **Bootstrap** class centralizes the process of initializing and registering the respective services using the **ServiceContainer** class. Platform-specific startup actions can also be invoked using the optional **Func** parameter in the Begin method. The Begin method is called from the **AppDelegate** for iOS, and **MainActivity** for Android respectively.
