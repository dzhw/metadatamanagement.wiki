# Architektur MDM
Dieses Dokument gibt zuerst einen Überblick über die aktuelle Architektur des MDM. Anschließend wird auf die wichtigsten Evolutionsschritte eingegangen, um einen Eindruck zu vermitteln, wie wir zu der aktuellen Architektur gekommen sind.  

## Aktuelle Architektur
Das MDM ist eine SPA ([Single Page Application](https://en.wikipedia.org/wiki/Single-page_application)) mit einem zustandslosen Server. Der Server nutzt mehrere externe Dienste u.a. für Datenpersistenz (MongoDB-as-a-Service), Suche (Elasticsearch-as-a-Service), DOI-Registrierung (DataCite), PID-Registrierung von Variablen (da|ra) und Prerendering für Crawler (Seo4Ajax). Die Benutzerauthentifizierung übernimmt der Server selbst (integrierter OAuth2-Server). Für Analytics wird Matomo eingesetzt.

[[images/architecture/overview.JPG]]

> **Hinweis:** Das Übersichtsbild ist veraltet. RabbitMQ (Message Broker) wurde entfernt, DOIs werden nicht mehr bei da|ra sondern bei DataCite registriert (da|ra nur noch für Variablen-PIDs) und der DLP OpenID Connect Identity Provider wird nicht verwendet.

### Frontend aka. Client
Der Client ist eine SPA ([Single Page Application](https://en.wikipedia.org/wiki/Single-page_application)) im Verzeichnis `mdm-frontend/`. Es handelt sich um eine hybride Anwendung aus [Angular](https://angular.dev/) (Version 16) und [AngularJS](https://angularjs.org/) (1.8). Der Großteil des Codes ist noch AngularJS und liegt unter `mdm-frontend/src/app/legacy/`. Die GUI-Komponenten von [Angular Material](https://material.angularjs.org/latest/) sind die Grundlage für das visuelle Design der Anwendung. Gebaut wird der Client mit der Angular CLI (`ng build`), die vom Maven-Build aufgerufen wird.

[Angular Ressourcen](https://docs.angularjs.org/api/ngResource/service/$resource) bilden eine Fassade für die Kommunikation mit dem HTTP-server.

### Server
Der Server ist eine [12-factor-app](https://12factor.net/) welche [Spring Boot (ein Java-Framework)](https://spring.io/projects/spring-boot) und Docker nutzt, um die 12 Faktoren in einer Java Anwendung zu implementieren. Aktuelle Versionen: Java 25, Spring Boot 4.1, MongoDB 8.3, Elasticsearch 8.19.

Der Server Prozess ist ein containerisierter Java-Prozess, der eine JSON-over-HTTP API (manchmal auch REST-API genannt) für die Kommunikation mit dem Client anbietet. Die REST-API wird aktuell mit [Spring MVC](https://docs.spring.io/spring/docs/current/spring-framework-reference/web.html) realisiert, was zur Folge hat, dass der Server jeden Request in einem separaten Thread abarbeitet. Die Benutzerauthentifizierung wird vom Server selbst übernommen (siehe [Authentifizierung](#authentifizierung)).

Der Server Prozess ist zustandslos und kann dadurch sehr einfach horizontal skaliert werden, indem einfach mehrere Instanzen gestartet bzw. gestoppt werden. Die Laufzeitumgebung für den Server Prozess (Platform-as-a-Service) ist ein [AWS Fargate Cluster](https://aws.amazon.com/de/fargate/). Da Fargate die Containerisierung nicht für uns übernimmt (im Gegensatz zu Cloudfoundry), erzeugen wir während des Buildprozesses ([Github Actions](https://github.com/dzhw/metadatamanagement/actions)) ein Containerimage und deployen dies zur [Amazon ECR](https://aws.amazon.com/de/ecr/).

Produktiv laufen aktuell 3 Containerinstanzen, die auf HTTP-Requests reagieren und eine Instanz, die regelmäßige Hintergrundaufgaben erledigt. Die Containerinstanzen werden von AWS automatisch neugestartet falls sie nicht mehr "gesund" sind, d.h. wenn sie auf spezielle HTTP Request nicht in einer vorgegebenen Zeit mit einem vorgegebenen Wert antworten.  

Die Webcontainerinstanzen können außerdem ein weiteres Containerimage instanziieren, welches zur [Erzeugung von Datensatzreports](https://github.com/dzhw/report-task) genutzt wird.

Der Loadbalancer von AWS übernimmt außerdem die Verteilung der HTTP-Requests auf die unterschiedlichen Containerinstanzen. Zusätzlich übernimmt er das SSL-Offloading.

Für die Fehleranalyse sammelt [AWS Cloudwatch](https://aws.amazon.com/de/cloudwatch/) die Logausgaben aller Server Instanzen ein. Metriken über CPU-Last, Memoryverbrauch, etc. sowie eigene Metriken werden von AWS Cloudwatch ebenfalls von den Containerinstanzen für die Fehleranalyse eingesammelt.

Es gibt drei Stages:
 - dev (für Entwickler, kontinuierlich deployed)
 - test (für UAT (User Acceptance Tests))
 - prod

Das folgende Bild zeigt die beteiligten Komponenten des dev-Systems:
[[images/architecture/aws_components_overview.png]]

Die AWS-Ressourcen werden mit [Terraform](https://www.terraform.io/) für alle drei Stages verwaltet.

Intern ist die Java Anwendung wie eine klassische Spring Anwendung strukturiert, d.h. es gibt fachliche Slices abgeleitet von den [Aggregates](https://martinfowler.com/bliki/DDD_Aggregate.html) (Studie/Datenpaket, Erhebung, Instrument, Frage, Datensatz, Variable, Publikation, Konzept) der Anwendung und technische Schichten (Web bzw. REST, Service, Repository).

### Externe Dienste
Der Server nutzt mehrere externe Dienste u.a. für Datenpersistenz (MongoDB-as-a-Service), Suche (Elasticsearch-as-a-Service), DOI-Registrierung (DataCite), PID-Registrierung von Variablen (da|ra) und Prerendering für Crawler (Seo4Ajax). Die Benutzerauthentifizierung übernimmt der Server selbst (integrierter OAuth2-Server). Für Analytics wird Matomo eingesetzt.

#### Primary Datastore - MongoDB
[MongoDB](https://docs.mongodb.com/) ist unsere primärer Datenstore, welcher eine normalisierte Form unserer [Aggregates](https://martinfowler.com/bliki/DDD_Aggregate.html) (Studie/Datenpaket, Erhebung, Instrument, Frage, Datensatz, Variable, Publikation, Konzept) persistiert. MongoDB-as-a-Service wird uns zur Verfügung gestellt von [Scalegrid](https://scalegrid.io/).

#### Secondary Datastore - Elasticsearch
[Elasticsearch](https://www.elastic.co/de/products/elasticsearch) ist unser sekundärer Datenstore, welcher eine stark denormalisierte Form unserer [Aggregates](https://martinfowler.com/bliki/DDD_Aggregate.html) (Studie, Erhebung, Instrument, Frage, Datensatz, Variable, Publikation, Konzept) indiziert, um dem Benutzer eine performante Suche auch über die Aggregatsgrenzen hinweg zu erlauben. Elasticsearch-as-a-Service wird uns zur Verfügung gestellt von [Elastic](https://www.elastic.co/de/).

#### E-Mail
Der Server nutzt [Amazon SES](https://aws.amazon.com/de/ses/) um den Benutzern HTML-E-Mails via SMTP zu senden. Diese Mails werden mit [Thymeleaf (eine Template Engine für HTML Dokumente)](https://www.thymeleaf.org/) serverseitig gerendert.

#### DataCite - DOI-Registrierung
Wir nutzen die JSON-REST-API von [DataCite](https://datacite.org/), um DOIs für unsere Daten- und Analysepakete bei jedem Release (und Pre-Release) zu registrieren bzw. zu aktualisieren (`DataCiteService`). Details siehe [[Metadata and DOI registration at DataCite|Metadata-and-DOI-registration-at-DataCite]].

#### da|ra - PID-Registrierung für Variablen
Die XML-API von [da|ra](https://www.da-ra.de/home/) wird nur noch zur Registrierung von PIDs für Variablen genutzt (`DaraPidClientService`). Diese Funktion ist in Produktion derzeit deaktiviert. Details siehe [[PID Registration|PID-Registration]].

#### Prerender - seo4ajax
Wir nutzen [seo4ajax](https://console.seo4ajax.com/), um Crawlern von Suchmaschinen und Bots von sozialen Netzwerken serverseitig gerendertes HTML zur Verfügung zu stellen. Seo4ajax hat einen eigenen Crawler, der regelmäßig unsere Seiten besucht und in einem Cache ablegt. Die Crawler und Bots bekommen dann die Seiten aus dem Cache.

#### Analytics - Matomo aka. Piwik
Wir nutzen dieselbe, von der HIS eG gehostete, Matomo-Instanz zur statistischen Auswertung von Benutzerzugriffen, wie die DZHW-Webseite. Dabei wird per Javascript u.a. getrackt, wie lange Besucher auf der Webseite waren, welche Suchbegriffe im MDM verwendet wurden und welche Materialien heruntergeladen wurden.

### Authentifizierung
Die Authentifizierung und Autorisierung der User erfolgt im MDM selbst. Der Server ist mit [Spring Authorization Server](https://spring.io/projects/spring-authorization-server) als OAuth2-Server konfiguriert (`OAuth2ServerConfiguration`, `RegisteredClientConfiguration`):
- Der Client meldet sich per Password-Grant am Token-Endpoint `/oauth/token` an. Zusätzlich wird der Refresh-Token-Grant unterstützt.
- Die ausgestellten (opaken) Tokens werden in MongoDB gespeichert (`MongoDbOAuth2AuthorizationService`) und bei jedem Request über `MongoOAuth2OpaqueTokenIntrospector` geprüft.
- Benutzer und Rollen liegen ebenfalls in MongoDB (`usermanagement`-Slice).

Ein externer Identity Provider (z.B. das DLP) wird nicht verwendet.

## Architekturevolution
Im Folgenden wird beschrieben, wie die aktuelle Architektur des MDM schrittweise entstanden ist.

### Projektstart (Evolutionsschritt 0)
Zu Projektbeginn waren bereits die folgenden Entscheidungen getroffen:
1. Teamstruktur: 3 Java-Entwickler (2x Junior, 1x Senior) und ein quantitativer (technikaffiner) Sozialwissenschaftler
2. Scrum als Vorgehensmodell
3. DevOps (You Build it, you run it!)
4. Keine (personenbezogenen) Befragungsdaten im System, um Datenschutzproblemen aus dem Weg zu gehen
5. Im Projektantrag wurden die folgenden Technologien erwähnt: JSF, PostgreSQL, Elasticsearch/Solr
6. Die Anzahl an Benutzern des Systems und die Menge der Daten waren nicht abschätzbar, beides soll langfristig gesehen steigen

### Evolutionsschritt 1
Auf Grund der Teamgröße und der DevOps Anforderung, wurde gleich auf Spring Boot und Pivotal Web Services (eine Cloudfoundry Instanz) gesetzt, weil dies im Java-Umfeld die kompletteste Lösung für die Implementierung und den professionellen Betrieb einer Spring Boot Web App war.

Da die Suche von Metadaten eine zentrale Anforderung an das System war wurde Elasticsearch als Datenbank ausgewählt. Der Einarbeitungsaufwand in den professionellen Betrieb von Elasticsearch erschien uns jedoch zu groß, daher buchten wir bei Pivotal Web Services eine kostenlose Entwicklerinstanz dazu.

Als Frontendtechnologie entschieden wir uns gleich gegen JSF, weil wir damit bereits in früheren Projekten schlechte Erfahrungen gemacht haben. Spring propagierte damals Thymeleaf für das serverseitige Rendern von HTML-Seiten, also starteten wir damit. Twitters Bootstrap wurde als CSS Framework verwendet, da wir kein Know-How und dementsprechend keine Zeit für GUI-Design hatten. Da wir auch kein großes Know-How in Javascript hatten entschieden wir uns möglichst wenig Javascript einzusetzen.

Als Entwicklungsplattform wurde von Anfang an Github als Versionsverwaltungssystem und [Travis CI](https://travis-ci.com/) für Continous Integration verwendet.

Dank SCRUM stellten wir die verwendeten Technologien früh in Frage und bemerkten folgendes:
1. Da wir nicht nur eine Metadatensuche, sondern auch eine Metadatenerfassung brauchten, reichte serverseitiges Rendern nicht mehr aus.  Wir mussten den aktuellen Zustand des Clients immer wieder zwischen Client und Server Hin- und Herübertragen, damit Thymeleaf die Seite in dem richtigen Zustand erzeugte (z.B. vom Benutzer hinzugefügte Formularfelder, offene Menüs,...).
Wir brauchten also mehr Javascript, als wir dachten.
2. Elasticsearch stellte sich als komplexe Technologie heraus. Ein Berater schulte uns und riet uns Elasticsearch nicht als primären Datenstore für die Metadatenerfassung zu nutzen.

### Evolutionsschritt 2
Wir entschieden uns PostgreSQL als primären relationalen Datenstore zu verwenden. Mit dem Spring Boot Server, und der Unterstützung von PostgreSQL durch Spring Data JPA, waren wir dabei sehr zufrieden. Pivotal Web Services hatte auch für PostgreSQL ein kostenloses Angebot für Entwickler.

Als Alternativen für das serverseitige Rendern von HTML booten sich damals AngularJS, React und EmberJS an. Da unsere Javascript-Fähigkeiten damals sehr begrenzt waren, waren wir froh, als wir [JHipster](https://www.jhipster.tech/) fanden, welches uns einen Großteil der Anwendung generieren konnte, inklusive automatischer Tests (sowohl statischer als auch dynamischer) und Paketierung für den Produktivbetrieb.    

JHipster generierte uns also einen zustandslosen Server mit PostgreSQL-Anbindung und AngularJS Client. Die Elasticsearch-Integration mussten wir selbst implementieren.

Wieder dank SCRUM stellten wir auch diese Technologien in Frage, nachdem wir den generierten Technologiestack verstanden hatten:
1. Da wir uns bei der Metadatenerfassung zuerst auf die Variablen konzentrierten, wurde uns das Mapping dieser Objekte auf die relationale PostgreSQL Datenbank schnell zu aufwändig und erschien uns auch unnötig. Variablen sind nämlich ein relativ komplexes [Aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html) mit vielen Teilobjekten.
2. Das automatisierte Testen des Clients wurde immer wichtiger und nur das Testen des Javascript-Codes ohne die View genügte uns nicht, zumal diese Art der Unittest für Java-Entwickler eine schwierige Hürde waren, was hauptsächlich an der ereignisgesteuerten Verarbeitung von Javascript lag.

### Evolutionsschritt 3
Wir ersetzten also PostgreSQL durch MongoDB, was sich dank Spring Data und Pivotal Web Services als unkompliziert herausstellte.

Um auch Änderungen am Client kontinuierlich testen zu können implementierten wir E2E-Tests in verschiedenen Browsern welche von Saucelabs zur Verfügung gestellt wurden.

Die Benutzeroberfläche war allerdings immer noch eine Baustelle:
1. Die Metadatenerfassung erforderte mehr GUI-Komponenten als Bootstrap bieten konnte (Autocomplete, Toasts, Datepicker, ...)
2. Auch die Metadatensuche brauchte bessere Lösungen, beispielsweise für Forschrittsanzeige.

### Evolutionsschritt 4
Da wir weder das Know-How noch die Zeit hatten, GUI-Komponenten selbst zu entwickeln, entschieden wir uns für Angular Material, was viele Komponenten mitlieferte.

### Evolutionsschritt 5
Da die Platform für unsere Server Container (Pivotal Web Services) lediglich in den USA zur Verfügung gestellt wird und das DZHW Interesse hat, Know-How bei einem großen Cloudprovider aufzubauen, entschieden wir uns für einen Umzug von Pivotal Web Services zu AWS Fargate in Frankfurt.

Verglichen mit Pivotal Web Services haben wir jetzt zwar mehr Aufwand, können dank Terraform allerdings die benötigte Infrastruktur bei AWS deklarativ und versionskontrolliert verwalten.

### Evolutionsschritt 6 (nicht umgesetzt)
Da ein Single-Sign-On zwischen DLP und MDM gewünscht wurde, sollte das mit Spring Security realisierte, interne Usermanagement durch einen externen Identity Provider (OpenID Connect kompatibel) ersetzt werden, der vom DLP bereitgestellt wird. Dieser Schritt wurde nicht in den Hauptzweig übernommen. Das MDM nutzt weiterhin sein internes Usermanagement.

### Evolutionsschritt 7
Upgrade des Technologiestacks auf Java 25, Spring Boot 4, MongoDB 8.3 und Elasticsearch 8.19. Das OAuth2-Setup wurde dabei auf Spring Authorization Server umgestellt. RabbitMQ und WebSockets (administrative Nachrichten an alle Benutzer) wurden entfernt. Die DOI-Registrierung wurde von da|ra auf DataCite umgestellt.

Damit sind wir bei der aktuellen Architektur angekommen. Aber auch diese stellen wir schon in Frage:
1. Die User Experiences wird von vielen kritisiert, da das MDM sich nicht in das Design der DZHW-Umsysteme integriert und auch nicht die Komplexität der Domäne vor dem Benutzer versteckt.
2. AngularJS wurde von Google mittlerweile komplett neu implementiert. Das neue, auf Typescript basierende, Angular löst viele Probleme, die wir auch festgestellt haben, wie z.B. lange Startup-Zeiten des Clients durch Parsen und Initialisieren des Javascript-Codes. Die Migration hat begonnen (hybride Anwendung), der Großteil des Codes ist aber noch AngularJS.
3. Multithreading zur Verarbeitung von HTTP-Requests ist ressourcenintensiv. [Webflux](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html#webflux) erscheint eine bessere Alternative.
4. [Microservice Architekturen](https://de.wikipedia.org/wiki/Microservices) versprechen eine bessere Modularisierung des Backends. Momentan favorisieren wir allerdings [Modulithen](https://github.com/odrotbohm/moduliths).  
5. Elasticsearch liefert nicht annähernd die gleichen Features (z.B. bessere Unterstützung der deutschen Sprache) wie die Google Search Engine, welche man auf der Google Cloud Platform dazubuchen könnte.
6. Dateien (z.B. Berichte, Codebooks,...) werden aktuell in MongoDB's GridFS gespeichert. Ein skalierbarer Objektstorage (z.B. Amazon S3) mit Versionierung erscheint uns sinnvoller.
