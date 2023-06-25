# Architectural Strategies
## N-Tiered Architecture
* Divides the application into multiple layers with specific responsibilities.
* Common tiers include the presentation/UI layer, business logic layer, and data access layer.

## MVC (Model-View-Controller)
* Separates the application logic into three interconnected components:
> * Model: Represents data and business logic.
> * View: Handles presentation layer and user interface.
> * Controller: Manages data flow and interactions between the model and view.
> * Enhances modularity, maintainability, and testability.

## Microservices
* Builds the application as a collection of small, independent services.
* Each service focuses on a specific business capability.
* Services can be deployed and scaled independently.
* Communication between services occurs via APIs.
* Provides flexibility, scalability, and fault isolation.

# Architectural Design
![architectural drawio](https://github.com/COS301-SE-2023/ABC-Service-Request-System/assets/85990372/621c8d99-d96b-4a02-8c7f-a4a144e52c1b)

# Architectural Quality Requirements
* Performance: Ensure the system meets response time and throughput requirements.
* Reliability: Design for high availability, fault tolerance, and error handling.
* Scalability: Handle increasing workloads and accommodate growth.
* Security: Protect the system and its data from unauthorized access and breaches.
* Maintainability: Enable easy changes and enhancements over the system's lifecycle.
* Usability: Provide intuitive user interfaces and accessibility across devices.
* Testability: Support effective and automated testing of the system.
* Interoperability: Enable seamless interaction and data exchange with other systems.

# Architectural Constraints
1. Client Requirements:
> * User interface constraints: The client may have specific user interface design guidelines or branding requirements that need to be followed.

2. Deployment Constraints:
> * Hosting environment: The system may need to be deployed on a specific infrastructure, such as on-premises servers or a cloud platform
> * Scalability requirements: The system may have to handle a high number of concurrent users or accommodate future growth.

3. Performance and Security:
> * Performance constraints: The system may have specific performance requirements, such as response time targets or throughput expectations. These constraints can influence architectural choices regarding caching, load balancing, or data storage optimizations.
> * Security requirements: The system has specific security requirements, such as encryption, access control.


# Technology Choices:
## The MEAN stack
1. MongoDB:
> * MongoDB is a NoSQL database that offers flexibility in data modeling and scalability. It stores data in a JSON-like format (BSON) and provides rich querying capabilities.
2. Express.js 
> * Express.js is a web application framework for Node.js. It provides a minimalist and flexible approach to building web applications and APIs. Express.js simplifies routing, middleware management, and request handling, making it well-suited for creating server-side components in our architecture.
3. Angular:
> * Angular is used for building dynamic and interactive web applications. It follows the MVC architectural pattern and provides a declarative approach to building user interfaces. Angular simplifies data binding, dependency injection, and component-based development, enhancing code maintainability and reusability.
4. Node.js:
> * Node.js is a runtime environment that allows JavaScript to run on the server-side. It provides an event-driven, non-blocking I/O model, making it efficient for handling concurrent requests. Node.js is known for its scalability and high performance, making it a good fit for building the backend components of your application.


