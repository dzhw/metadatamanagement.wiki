# System Architecture
This page gives an overview over the current system architecture. It was heavily influenced by [JHipster](https://www.jhipster.tech/) and [Spring Boot](https://spring.io/projects/spring-boot).
[[images/architecture/overview.JPG]]

## Frontend aka. Client
The client is a SPA ([Single Page Application](https://en.wikipedia.org/wiki/Single-page_application)) implemented with [AngularJS](https://angularjs.org/). The GUI components of [Angular Material](https://material.angularjs.org/latest/) provide the CSS framework we mostly use.

## Backend fka. Server
The server is a [12-factor-app](https://12factor.net/) which leverages [Spring Boot](https://spring.io/projects/spring-boot) and [Cloudfoundry](https://www.cloudfoundry.org/) to implement the twelve factors in the Java world. Due to [Spring MVC](https://docs.spring.io/spring/docs/current/spring-framework-reference/web.html) it is currently handling client request through multi-threading. We might migrate to an event-driven approach in the future ([Webflux](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html#webflux)).

The server process is stateless, therefore it can be scaled horizontally by simply running more instances. Cloudfoundries loadbalancer automatically takes care of the rest. Cloudfoundries loggregator collects and streams the output of all relevant components. Containerization is completely hidden from us thanks to Cloudfoundry. Cloudfoundry keeps the server processes alive by doing an HTTP request regularly and restarting them if there are problems.

The server provides a (mostly) JSON over HTTP(s) API (sometimes called REST) to the client and uses OAuth2 for authentication which is implemented by [Spring Security](https://spring.io/projects/spring-security).

Internally the server uses the common Spring layering (web, service, repository) and is sliced by [Aggregates](https://martinfowler.com/bliki/DDD_Aggregate.html). The server uses Spring's application events in order to communicate between the different slices.

We have decided not to use [microservices](https://de.wikipedia.org/wiki/Microservices) in order to avoid the problems which occur when you need to manage multiple different processes. The term [modulith](https://github.com/odrotbohm/moduliths) better matches our server architecture.

## External Services
The server instances use several external services for storage, searching and communication with the user:

### MongoDB
[MongoDB](https://docs.mongodb.com/) is our primary datastore which means that we use this document oriented database to store a normalized view of our [domain model](https://github.com/dzhw/metadatamanagement/wiki/Domain-Model). Currently we use GridFS to store all kinds of files. One example for these files are code books ([variable reports](https://metadata.fdz.dzhw.eu/public/files/data-sets/dat-gra2005-ds1$-2.0.0/attachments/dsreport-gra2005-ds1.pdf)) which we generate for the data sets in the system.

### Elasticsearch
[Elasticsearch](https://www.elastic.co/de/products/elasticsearch) is our secondary datastore which means that we store a heavily denormalized view of our [domain model](https://github.com/dzhw/metadatamanagement/wiki/Domain-Model) here in order to provide fast search across domain object boundaries.

### E-Mail
The server uses [SendGrid](https://sendgrid.com/) in order to deliver HTML mails. We leverage [Thymeleaf](https://www.thymeleaf.org/) as template engine for composing the HTML mails.

### RabbitMQ
We use [RabbitMQ](https://www.rabbitmq.com/) as [Message Broker](https://en.wikipedia.org/wiki/Message_broker) to broadcast messages via [WebSocket](https://developer.mozilla.org/de/docs/WebSockets) to all users.

### da|ra
We use [da|ra's](https://www.da-ra.de/home/) XML-API to register DOIs for our data products (studie) on each release. We leverage [Freemarker](https://freemarker.apache.org/) for generating schema compliant XMLs.
