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
