Some may wonder what the differences are between this implementation of a FIM/MIM client and the FIM Proxy Client used by Microsoft Consulting Services.

1. Open Source and accessible via GitHub!
1. Available via NuGet for simple inclusion into your .NET app: "Install-Package IdmNet"
1. It is 100% Unit-tested.  This version is developed using TDD and uses Dependency Injection to make unit testing easier.
1. Convenience classes like Person, Group, etc. that allow for an easier development story.
1. It is developed to support the Identity Manager REST API
1. Greatly simplified in certain ways - for example, we've eliminated most Exception Classes. They weren't serializable, which is required for the REST API's reporting of error information.
1. Greatly simplified the classes that were required to support the building of the native SOAP messages required to talk to the Identity Manager Service.
1. Connecting to Identity Manager is more flexible, removing the hard-wired method for connecting while maintaining a convenience Factory class that allows one to connect to Identity Manager via the "service account" style of interaction with the Identity Manager service.
1. Querying Identity Manager for data is centralized with a SearchCriteria class that allows you to specify things like XPath filter, which attributes to return, sorting of the results and page size of search results.
1. All operations are Asynchronous in nature, allowing for development of non-blocking io-based apps.
1. Eliminated any non-essential trips between the client and server (such as Delete checking that a resource exist before deleting it - if you have an ObjectID/Resource ID, you can be pretty sure that it exists.  If not, you can catch the exception rather than wasting a second trip to the server to check for existence.
1. Modification of multiple attributes is handled through the Changes class rather than making the main resource class a confusing mess.
1. Did we mention it was open source?  Something not working correctly or have you implemented a cool new feature on top of this client implementation?  Just issue a pull request!
