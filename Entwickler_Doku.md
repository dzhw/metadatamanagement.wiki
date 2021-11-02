# Einleitung
Dieses Dokument soll Entwicklern als Einstieg in die Weiterentwicklung des MDM dienen. Es gibt dafür einen Überblick über die folgenden Punkte:
1. Was macht das MDM eigentlich?
2. Welche Komponenten sind weiterzuentwickeln?
3. Welche Komponenten sind für den Betrieb relevant?

## 1. Was macht das MDM eigentlich?
Das [MDM (MetaDataManagement)](https://metadata.fdz.dzhw.eu) verwaltet und veröffentlicht die Metadaten zu den Forschungsdaten (SUFs und CUFs, Scientific-Use-Files und Campus-Use-Files), die das FDZ (Forschungsdatenzentrum) Studierenden und Forschenden zur Verfügung stellt. Es unterscheidet dabei im wesentlichen die folgenden Benutzerrollen:
1. Public User (Studierende und Forschende, die Zugang zu Forschungsdaten des FDZs beantragen wollen)
2. Data Provider (Forschende, die ihre Forschungsdaten im FDZ abgeben und der wissenschaftlichen Community zur Sekundärnutzung bereitstellen wollen)
3. Publisher (FDZ-Mitarbeiter*innen, die die Forschungsdaten kuratieren und für die Öffentlichkeit freigeben)

![Context Diagram](images/architecture/context_diagram.jpg)

Public User können veröffentlichte Forschungsdaten (Datenpakete) im MDM suchen und in ihren Warenkorb legen. Der Beantragungsprozess findet dann im [DLP (Dienstleistungsportal)](https://www.fdz.dzhw.eu/de/form/data-usage-application) statt, welches sich den Warenkorb über die [Order-API](https://metadata.fdz.dzhw.eu/api/swagger-ui/index.html?configUrl=/api/api-docs/swagger-config#/Order%20Resource) des MDM holt.

Data Provider und Publisher müssen sich am MDM anmelden und arbeiten dann gemeinsam in einem Datenaufbereitungsprojekt daran, die Metadaten zu den Forschungsdaten zu erfassen, um sie zu veröffentlichen. Das folgende Diagramm gibt einen Überblick über die Domänenobjekte und ihre Relationen.
![Domain Model](images/domain-model.png)

Eine aus dem Code generierte JavaDoc kann [hier](https://dzhw.github.io/metadatamanagement/) gefunden werden.

### 1.1 [Datenaufbereitungsprojekte](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/projectmanagement/domain/DataAcquisitionProject.html)
Datenaufbereitungsprojekte oder kurz Projekte werden durch angemeldete Publisher in der Seitenleiste des Clients angelegt und im [Projektcockpit](https://metadatamanagement.readthedocs.io/de/latest/03_ProjektCockpit.html) bearbeitet.

Projekte - und damit die in dem Projekt angelegten Metadaten - können entweder der Gruppe der Publisher oder der Gruppe der Data Provider zur Bearbeitung zugewiesen sein. Das Zuweisen zur jeweils anderen Projektgruppe ist im Projektcockpit möglich. Ein Projekt dient entweder der Veröffentlichung eines Datenpakets und seiner Metadaten, oder der Veröffentlichung eines Analysepakets und seiner Metadaten. Mit der Veröffentlichung einer Version größer oder gleich 1.0.0 werden die Metadaten auch über da|ra veröffentlicht und dabei wird eine DOI (Digital Object Identifier) registriert. Details dazu finden sich hier:
https://github.com/dzhw/metadatamanagement/wiki/Metadata-and-DOI-registration-at-dara

Bei der Veröffentlichung einer Projektversion entstehen "Schattenkopien" der aktuellen Mastermetadaten, d.h. jedes Objekt des Projektes (Datenpaket, Erhebungen, Instrumente, Fragen, Datensätze, Variablen Analysepaket, ... und Attachments) wird kopiert. Schattenkopien kennen die optionale ID ihrer Nachfolgerversion (`successorId`) und die ID ihres Masters (`masterId`). Masterobjekte erkennt man daran, dass `id` und `masterId` übereinstimmen. Bei Schattenkopien haben eine `id` der Form `{masterId}-{version}`. Schattenkopien mit Version größer oder gleich 1.0.0 können nicht gelöscht werden, da bei da|ra eine öffentlich zugängliche Landing Page (die öffentlich Datenpaket- bzw. Analysepaketdetailseite) registriert wurde. Wenn ein Nachfolgeversion existiert können Projektversionen jedoch im Projektcockpit versteckt werden, so dass sie nicht mehr bestellbar sind.

Projekte können gelöscht werden, solange noch keine Version veröffentlicht wurde. Auf den Stages local, dev und test können Projekte auch nach Veröffentlichung gelöscht werden. Beim Löschen eines Projektes werden alle in dem Projekt enthaltenen Metadaten und Attachments gelöscht.

Der Code für das Projektmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/projectmanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/webapp/scripts/dataacquisitionprojectmanagement

### 1.2 [Datenpakete](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/datapackagemanagement/domain/DataPackage.html)
versionierbar, schattenkopierbar, hat attachments, internationalisiert, markdown in manchen feldern

#### 1.2.1 [Erhebungen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/surveymanagement/domain/Survey.html)
versionierbar, schattenkopierbar, hat attachments,

#### 1.2.2 [Instrumente](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/instrumentmanagement/domain/Instrument.html)
versionierbar, schattenkopierbar, hat attachments,

#### 1.2.3 [Fragen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/questionmanagement/domain/Question.html)
versionierbar, schattenkopierbar, hat attachments, import über GUI, questionMetadataPreparation
https://github.com/dzhw/FDZ_Allgemein/wiki/Fragen-(Questions)

#### 1.2.4 [Datensätze](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/datasetmanagement/domain/DataSet.html)
versionierbar, schattenkopierbar, hat attachments,
https://github.com/dzhw/FDZ_Allgemein/wiki/Datens%C3%A4tze-(Datasets)

#### 1.2.5 [Variablen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/variablemanagement/domain/Variable.html)
versionierbar, schattenkopierbar, hat attachments, import über GUI, variableMetadataPreparation
https://github.com/dzhw/FDZ_Allgemein/wiki/Variablen-(Variables)

#### 1.2.6 [Konzepte](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/conceptmanagement/domain/Concept.html)
versionierbar, hat attachments

### 1.3 [Publikationen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/relatedpublicationmanagement/domain/RelatedPublication.html)
hat attachments, import über GUI von citavi
https://github.com/dzhw/fdz_related_publications/wiki

### 1.4 [Analysepakete](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/analysispackagemanagement/domain/AnalysisPackage.html)
versionierbar, schattenkopierbar, hat attachments,

### 1.5 [Warenkorb (Order)](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/ordermanagement/domain/Order.html)

## 2. Welche Komponenten sind weiterzuentwickeln?
In diesem Abschnitt werden alle Komponenten, die für das MDM entwickelt wurden und die somit für die Weiterentwicklung relevant sind, beschrieben. Das folgende Bild gibt eine grobe Übersicht.
![Architekturübersicht](images/architecture/overview.JPG)

Die folgenden Repos enthalten den Code der eigenentwickelten Komponenten.

### 2.1 [dzhw/metadatamanagement](https://github.com/dzhw/metadatamanagement)
Das Repo [`dzhw/metadatamanagement`](https://github.com/dzhw/metadatamanagement) enthält das Frontend und das Backend des MDMs:
- Frontend (AngularJS): https://github.com/dzhw/metadatamanagement/tree/development/src/main/webapp
- Backend (Spring Boot, Spring MVC): https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement

Die [README](https://github.com/dzhw/metadatamanagement#readme) beschreibt, welche Abhängigkeiten sich sowohl Frontend- als auch Backendentwickler auf ihrem Rechner installieren müssen, um das MDM weiterzuentwickeln.
ci/cd (branches, master protected)
testing (integration, e2e, codecov)
snyk, saucelabs, zenodo
dev/test/prod
#### 2.1.1 [dzhw/metadatamanagement-modelio](https://github.com/dzhw/metadatamanagement-modelio)
https://sourceforge.net/projects/modeliouml/files/3.4.1/
java 1.8

### 2.2 [dzhw/report-task](https://github.com/dzhw/report-task)

### 2.3 [dzhw/variableMetadataPreparation](https://github.com/dzhw/variableMetadataPreparation)

### 2.4 [dzhw/questionMetadataPreparation](https://github.com/dzhw/questionMetadataPreparation)

### 2.5 [dzhw/mdm-python-client](https://github.com/dzhw/mdm-python-client)

## 3. Welche Komponenten sind für den Betrieb relevant?

In diesem Abschnitt werden alle Komponenten beschrieben, die für den Betrieb des MDM relevant sind. Das folgende Bild gibt einen groben Überblick über die Komponenten, die für den Betrieb bei AWS relevant sind.
![Architecture](https://github.com/dzhw/metadatamanagement/wiki/images/architecture/aws_components_overview.png)

***Zu beachten ist:***
1. TravisCI wurde mittlerweile durch GitHub Actions ersetzt.
2. Aktuell wird ein OpenID Connect Identity Provider mit dem DLP realisiert. Dieser ist in der Übersicht nicht vorhanden.
3. Der `dataset-report-task` heißt mittlerweile `report-task`
4. Die folgenden Komponenten sind hier nicht abgebildet: Seo4Ajax, Google Search Console, Matomo, Uptimerobot

Eine Erläuterung der Systemarchitektur und wie es zu dieser gekommen ist, befindet sich [hier](https://github.com/dzhw/metadatamanagement/wiki/Architektur).

### 3.1 AWS / Terraform

### 3.2 MongoDB (scalegrid)
MongoDB ist unser primärer Datenstore, d.h. die Domänenobjekte und sonstige Daten werden hier persistiert. Es gibt jeweils eine Collection für die oben erwähnten Domänenobjekte. Zusätzlich gibt es noch Collections von [Javers (prefix `jv`)](https://javers.org/) für die Objektversionierung , User-/Identitymanagement und für Hintergrundaufgaben (Queues und Tasks). GridFS wird ebenfalls genutzt zur Speicherung sogenannter "Attachments" and den Domänenobjekten. Indices werden von der Anwendung (`dzhw/metadatamanagement`) gesetzt.

[Scalegrid](https://console.scalegrid.io/) betreibt für uns je Stage (dev, test, prod) eine Instanz bei AWS Frankfurt. Für den Zugang mit einem MongoDB-Client werden SSL-Zertifikate benötigt. Diese sind hier zu finden:

```
s3://metadatamanagement-private/ca_cert_mongodb_Dev.txt
s3://metadatamanagement-private/ca_cert_mongodb_Test.txt
s3://metadatamanagement-private/ca_cert_mongodb_Prod.txt
```

Scalegrid macht tägliche DB-Backups und hält diese 14 Tage vor. Sie können über die Web-UI restored werden.

Zugangsdaten zu den einzelnen Instanzen sind unter `s3://metadatamanagement-private/sensitive_variables.tf` zu finden.

### 3.3 Elasticsearch (elastic.co)
Elasticsearch ist unser sekundärer Datenstore, d.h. alle Daten liegen weitestgehend normalisiert im primären Datenstore (MongoDB) und werden zusätzlich für die Volltextsuche denormalisiert in Elasticsearch gespeichert.

[Elastic.co](https://cloud.elastic.co/) betreibt für uns je Stage (dev, test, prod) eine Instanz bei AWS Frankfurt. Die Indices werden von der Anwendung (`dzhw/metadatamanagement/src/main/resources/elasticsearch`) verwaltet und automatisch beim Deployment neu erstellt, wenn sich der Zeitstempel in der [indices_verson.json](https://github.com/dzhw/metadatamanagement/blob/development/src/main/resources/elasticsearch/indices_version.json) geändert hat. Unter "Verfügbarkeit externer Dienste" -> "Reindizieren" kann dieser Prozess auch manuell angestoßen werden.

Zugangsdaten zu den einzelnen Instanzen sind unter `s3://metadatamanagement-private/sensitive_variables.tf` zu finden.

### 3.4 CloudAMQP (Message Broker, RabbitMQ)
[CloudAMQP](https://customer.cloudamqp.com/instance) betreibt für uns je Stage (dev, test, prod) eine kostenlose RabbitMQ Instanz bei AWS Frankfurt. Der kostenlose Plan umfasst lediglich 20 Connections.

Dieser Message Broker wird verwendet, um allen per Websocket verbundenen Clients Nachrichten zu schicken (in der GUI: Benutzer:innenverwaltung -> oranger Papierflieger). Bisher wurde diese Funktionalität lediglich verwendet, um die aktiven User direkt vor dem Deployment einer neuen Version über die bevorstehende Downtime zu informieren.

Zugangsdaten zu den einzelnen Instanzen sind unter `s3://metadatamanagement-private/sensitive_variables.tf` zu finden.

### 3.5 da|ra
da|ra ist der Dienst bei dem das MDM eine DOI (Digital Object Identifier) für veröffentlichte Datenpaket- und Analysepaketversionen zusammen mit einigen Metadaten registriert. Details dazu finden sich hier:
https://github.com/dzhw/metadatamanagement/wiki/Metadata-and-DOI-registration-at-dara

Lokale Entwicklersysteme und das Dev- und Testsystem nutzen folgende da|ra Instanz: https://labs.da-ra.de/dara/mydara/index?lang=en

Das Produktivsystem nutzt folgende Instanz: https://www.da-ra.de/dara/mydara/index?lang=en

Zugangsdaten sind unter `s3://metadatamanagement-private/sensitive_variables.tf` zu finden.

### 3.6 seo4ajax (Prerender-as-a-Service)
Wir nutzen [seo4ajax](https://console.seo4ajax.com/), um Bots und Crawlern eine reine (gerenderte) HTML-Version unserer AngularJS-Seiten auszuliefern. Dynamisch gesetzte Meta-Tags für z.B. [Schema.org](https://schema.org/Dataset), [Open Graph](https://ogp.me/) und Twitter werden dadurch für die Bots und Crawler verfügbar gemacht. Seo4ajax hat seinen eigenen Crawler, der regelmäßig die öffentlichen Seiten des MDMs rendert und für andere Bots und Crawler cacht. Dabei wird auch eine sitemap erstellt.

Der Filter der die Weiterleitung von Botanfragen an seo4ajax macht, ist hier zu finden: [Seo4AjaxFilter.java](https://github.com/dzhw/metadatamanagement/blob/development/src/main/java/eu/dzhw/fdz/metadatamanagement/common/rest/filter/Seo4AjaxFilter.java)

Da wir nur einen Plan für 100.000 Seiten (aktuell 62.000 genutzt) haben, werden die Variablendetailseiten nicht gerendert. Es werden auch nur die Seiten des Produktivsystems gerendert.

Die Rechnung muss jeden Monat an die Buchhaltung und an Daniel Buck weitergeleitet werden.

### 3.7 Google Search Console
Die [Google Search Console](https://search.google.com/search-console?resource_id=https%3A%2F%2Fmetadata.fdz.dzhw.eu%2F&hl=de) gibt Auskunft darüber, welche Seiten vom Google Crawler indiziert wurden und über welche Suchparameter potentielle Datennutzer:innen zum MDM gekommen sind.

Der Google Crawler bekommt dabei eine von seo4ajax gerenderte Version unserer Seiten ausgeliefert.

### 3.8 Matomo aka Piwik
Wir tracken aktuell das Benutzerverhalten mit Matomo. Eine Übersicht darüber, was wir tracken, ist hier zu finden:
https://github.com/dzhw/metadatamanagement/wiki/Web-Analytics

Die Matomoinstanz wird von Ruth Coordes zusammen mit dem IT-Support betrieben und ist hier zu finden (nur aus dem DZHW-Netz verfügbar):
https://webstat-admin.dzhw.eu/piwik/

Im Code (`dzhw/metadatamanagement`) findet man die Stellen, die für das Tracken verantwortlich sind, wenn man nach `_paq` bzw. `analytics` sucht.

### 3.9 Slack
Wir nutzen aktuell den Slack-Channel `mdm-devops` um Events von Github (Actions, Issues, Releases) zu empfangen und um Alarme von AWS Cloudwatch und Uptimerobot zu empfangen.

Der Slack-Channel `mdm-review` wird genutzt, um das Scrum Event "Sprint Review" durchzuführen.

### 3.10 Uptimerobot
[Uptimerobot](https://uptimerobot.com/dashboard.php) ist ein Dienst, der periodisch HTTP-Anfragen an unsere Spring Boot Health Endpoints schickt und bei Fehlern eine Nachricht an den Slack-Channel `mdm-devops` sendet. Es sind aktuell die folgenden Endpoints konfiguriert:

|Name       |Endpoint                                            |
|-----------|----------------------------------------------------|
|Dara Health|https://metadata.fdz.dzhw.eu/management/health/dara |
|Elasticsearch Health|https://metadata.fdz.dzhw.eu/management/health/elasticsearch
|Index HTML|https://metadata.fdz.dzhw.eu |
|Info (no SSL)|http://metadata.fdz.dzhw.eu/management/info |
|Mail Health|https://metadata.fdz.dzhw.eu/management/health/mail |
|Mongo Health| https://metadata.fdz.dzhw.eu/management/health/mongo |
|Seo4Ajax Health| https://metadata.fdz.dzhw.eu/management/health/seo4Ajax |

### 3.11 Docker Hub
Aktuell nutzen wir Docker Hub nicht mehr, sondern nutzen [Amazon ECR (Elastic Container Registry)](https://eu-central-1.console.aws.amazon.com/ecr/repositories?region=eu-central-1) zum deployen unserer container images (`dzhw/metadatamanagement` und `dzhw/report-task`). Es gibt allerdings noch die Organisation DZHW bei Docker Hub:
https://hub.docker.com/orgs/dzhw
