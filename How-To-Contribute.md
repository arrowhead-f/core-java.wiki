This article is a work in progress

# About the Core Systems in  general
The aim of this project and framework is to provide a SOA based orchestration tool for industrial systems, like factory plants, smart buildings and other IoT based systems. The goal is to support a wide range of different systems, making Arrowhead platform independent. The framwork is divided into Core System modules, each Core System has its own role. Here is a brief summary of the currently existing and most mature Core Systems:

* **Service Registry**: Arrowhead Systems register and revoke the Services they offer using this Core System. The stored information also includes the http endpoint where the offered Service is accessible.
* **Orchestrator**: Arrowhead Systems turn to the Orchestrator with Service requests if they wish to consume various Services. The initiated orchestration process returns with a single or a list of Service Providers that are suitable to the request. After orchestration, the requester System has to consume the specified Service from the specified Provider(s).
* **Authorization System**: the Orchestrator queries this Core System for checking authorization information. This System stores the intra-cloud and inter-cloud access rights. It is also responsible for issuing authorization token – if needed. 
* **Gatekeeper**: this Core System assists in handling all the inter-cloud orchestrational tasks among Arrowhead Local Clouds. They provide two Services for their Orchestrators: the Global Service Discovery and Inter-Cloud Negotiations services.
* **Gateway**: this Core System is responsible for creating a data path between the provider and consumer Arrowhead Systems, when these systems are in different Local Clouds. The Gateway services are used by the Gatekeeper. This Core System can also provide payload encryption.
* **Event Handler**: provides an MQTT-like service. Arrowhead Systems can subscribe to event types, and publish events. This Core System propagates the events to the subscribers, and can give feedback to the event publisher.

There are also many other Core Systems currently in the design or initial implementation phase, such as Data Manager, Choreographer, Certificate Authority, Translator, System Registry, Device Registry, etc.

# Branching and versioning strategy in this repository
The master branch always contains the latest release of the framework. Each release has its own release branch, and active development happens in the develop branch. Feature branches are usually used when a new module or bigger change is being developed, which requires multiple commits over a period of time. The last naming convention is bug fixing branches, working on fixing an issue within the code. Feature and bug fix branches should be merged into the develop branch eventually.

We use [semantic versioning](https://semver.org/) for the project. In practice this means a collection of small bug fixes and improvements increase the patch number, new features or database changes increase the minor number, and non-backward compatible JSON schema changes result in increased major number.

If you would like to contribute, clone the repository and submit pull requests for review.

# About the code structure
The framework is written in Java 8, and Maven is used for dependency management. There is a `common` module, which is a dependency for every Core module. The `common` module contains all the domain and entity classes, and other important shared classes, such as `DatabaseManager.java`. Summary about the packages and important classes inside this module:

* `database` package: contains all the entity classes (classes that are mapped to the database). This includes basic descriptor classes as well: `ArrowheadSystem`, `ArrowheadService`, `ArrowheadCloud`.
* `exception` package: has all the custom exceptions used by the code base, plus exception mappers which translate a certain type of thrown exception into a HTTP error response with our custom `ErrorMessage` payload.
* `filter` package: the logic inside filters are either executed before or after each HTTP request is processed by the business logic. This could mean adding headers to the response for example, or doing custom access control.
* `json` package: contains configuration for JSON de/serialization
* `messages` package: has all the DTOs which are sent between Core Systems (and Application Systems)
* `misc` package: helper classes not fitting in any other category
* `web` package: has resource (or REST controller in Spring) classes for the basic descriptor classes, which provide CRUD methods. These classes are registered with the web servers if the given Core System needs to deal with the given entity class.
* `ArrowheadMain` class: an abstract class that provides functionalities such as reading the command line parameters, starting the web server and registering services into the Service Registry.
* `DatabaseManager` class: creates the database connection and provides CRUD methods for any entity type.
* `Utility` class: contains various static utility methods.

Each Core System module has its own resource classes, defining the REST endpoints. Classes with a name ending with "Api" contains the REST endpoints meant for the frontend management tool application. Each Core System also has a main class overriding `ArrowheadMain`, and most modules have service classes containing business logic.
