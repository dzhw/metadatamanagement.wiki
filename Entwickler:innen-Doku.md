# Einleitung
Dieses Dokument soll Entwickler:innen als Einstieg in die Weiterentwicklung des MDM dienen. Es gibt dafür einen Überblick über die folgenden Punkte:
1. [Was macht das MDM eigentlich?](#1-was-macht-das-mdm-eigentlich)
2. [Welche Komponenten sind weiterzuentwickeln?](#2-welche-komponenten-sind-weiterzuentwickeln)
3. [Welche Komponenten sind für den Betrieb relevant?](#3-welche-komponenten-sind-f%C3%BCr-den-betrieb-relevant)

In diesem Dokument werden weitere Dokumente verlinkt, die einen höheren Detaillierungsgrad haben und daher auch gelesen werden sollten.

## 1. Was macht das MDM eigentlich?
Das [MDM (MetaDataManagement)](https://metadata.fdz.dzhw.eu) verwaltet und veröffentlicht die Metadaten zu den Forschungsdaten (Scientific-Use-Files (SUFs) und Campus-Use-Files (CUFs), sowie Skripte), die das FDZ (Forschungsdatenzentrum) Studierenden und Forschenden zur Verfügung stellt. Es unterscheidet dabei im wesentlichen die folgenden Benutzerrollen:
1. Public User (Studierende und Forschende, die Zugang zu Forschungsdaten des FDZs beantragen wollen)
2. Data Provider (Forschende, die ihre Forschungsdaten im FDZ abgeben und der wissenschaftlichen Community zur Sekundärnutzung bereitstellen wollen)
3. Publisher (FDZ-Mitarbeiter*innen, die die Forschungsdaten kuratieren und für die Öffentlichkeit freigeben)
4. Admin (FDZ-Mitarbeier*innen, die die Benutzer- und Rollenverwaltung machen)

![Context Diagram](images/architecture/context_diagram.jpg)

Public User können veröffentlichte Forschungsdaten (Datenpakete und Analysepakete) im MDM suchen und in ihren Warenkorb legen. Der Beantragungsprozess findet dann im [DLP (Dienstleistungsportal)](https://www.fdz.dzhw.eu/de/form/data-usage-application) statt, welches sich den Warenkorb über die [Order-API](https://metadata.fdz.dzhw.eu/api/swagger-ui/index.html#/Order%20Resource) des MDM holt.

Data Provider und Publisher müssen sich im MDM anmelden. Sie arbeiten gemeinsam in einem Datenaufbereitungsprojekt daran, die Metadaten zu den Forschungsdaten zu erfassen, um sie zu veröffentlichen.

Das folgende Diagramm gibt einen Überblick über die Domänenobjekte und ihre Relationen.
![Domain Model](images/domain-model.png)

Eine aus dem Code generierte JavaDoc kann [hier](https://dzhw.github.io/metadatamanagement/) gefunden werden. Nachfolgend werden die Domänenobjekte erläutert.

### 1.1 [Datenaufbereitungsprojekte](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/projectmanagement/domain/DataAcquisitionProject.html)
Datenaufbereitungsprojekte oder kurz Projekte werden durch angemeldete Publisher in der Seitenleiste des Clients angelegt und im [Projektcockpit](https://metadatamanagement.readthedocs.io/de/latest/03_ProjektCockpit.html) bearbeitet.

Projekte - und damit die in dem Projekt angelegten Metadaten - können entweder der Gruppe der Publisher oder der Gruppe der Data Provider zur Bearbeitung zugewiesen sein. Das Zuweisen zur jeweils anderen Projektgruppe ist im Projektcockpit möglich. Ein Projekt dient entweder der Veröffentlichung eines Datenpakets und seiner Metadaten, oder der Veröffentlichung eines Analysepakets und seiner Metadaten. Mit der Veröffentlichung einer Version größer oder gleich 1.0.0 werden die Metadaten auch bei DataCite veröffentlicht und dabei wird eine DOI (Digital Object Identifier) zu dem entsprechenden Datenpaket oder Analysepaket registriert. Details dazu finden sich hier:
[[Metadata and DOI registration at DataCite|Metadata-and-DOI-registration-at-DataCite]]

Bei der Veröffentlichung einer Projektversion entstehen "Schattenkopien" der aktuellen Mastermetadaten. Das bedeutet, dass jedes Objekt des Projektes (Datenpaket, Erhebungen, Instrumente, Fragen, Datensätze, Variablen Analysepaket, ... und Attachments) kopiert wird. Damit wird der Zustand des Projektes zu diesem Zeitpunkt festgehalten. Schattenkopien kennen die optionale ID ihrer Nachfolgerversion (`successorId`) und die ID ihres Masters (`masterId`). Masterobjekte erkennt man daran, dass `id` und `masterId` übereinstimmen. Die Schattenkopien haben eine `id` der Form `{masterId}-{version}`. Schattenkopien mit Version größer oder gleich 1.0.0 können nicht gelöscht werden, da bei DataCite eine öffentlich zugängliche Landing Page (die öffentliche Datenpaket- bzw. Analysepaketdetailseite) registriert wurde. Sobald eine Nachfolgeversion existiert, können Projektversionen jedoch im Projektcockpit versteckt werden. Damit sind sie nicht mehr über den Warenkorb beantragbar.

Projekte können gelöscht werden, solange noch keine Version veröffentlicht wurde. Auf den Stages local, dev und test können Projekte auch nach Veröffentlichung gelöscht werden. Beim Löschen eines Projektes werden alle in dem Projekt enthaltenen Metadaten und Attachments gelöscht.

Der Code für das Projektmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/projectmanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/dataacquisitionprojectmanagement

### 1.2 [Datenpakete](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/datapackagemanagement/domain/DataPackage.html)
[Datenpakete](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/datapackagemanagement/domain/DataPackage.html), auch SUFs (Scientific-Use-Files) genannt, beschreiben die Daten, die das FDZ der wissenschaftlichen Community neben Analysepaketen zur Verfügung stellt. Public User können veröffentlichte Datenpakete über den Warenkorb im MDM beantragen.

Ein Projekt enthält maximal ein Datenpaket und seine untergeordneten Domänenobjekte (Erhebungen, Datensätze, Variablen, Instrumente und Frage). Datenpakete werden mit Javers versioniert. Sie können Attachments (z.B. den Daten- und Methodenbericht) haben, welche in GridFS gespeichert werden und deren Metadaten ebenfalls mit Javers versioniert werden. Die Datenpaketübersicht ist eines dieser Attachments, welches im Gegensatz zu den anderen automatisiert mit dem `dzhw/report-task` erzeugt werden kann. Manche Felder von Datenpaketen (z.B. `description`) können Markdown zur Formatierung beinhalten.

Die Erfassung der Datenpakete und ihrer Attachments geschieht über das [Projektcockpit](https://dev.metadata.fdz.dzhw.eu/de/projects/gra2005) in einer [Eingabemaske](https://dev.metadata.fdz.dzhw.eu/de/data-packages/new). Bei Veröffentlichung des Projektes entstehen, wie unter 1.1 beschrieben, Schattenkopien. Zusätzlich wird bei Versionen größer oder gleich 1.0.0 eine DOI zu dem Datenpakt registriert (siehe auch 1.1).

Der Code für das Datenpaketmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/datapackagemanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/datapackagemanagement

#### 1.2.1 [Erhebungen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/surveymanagement/domain/Survey.html)
[Erhebungen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/surveymanagement/domain/Survey.html) beschreiben einen Zeitraum in dem die Daten des Datenpakets beispielsweise mit einer Onlinebefragung erhoben wurden.

Zu einem Datenpaket können mehrere Erhebungen gehören. Erhebungen werden mit Javers versioniert. Sie können Attachments haben, welche in GridFS gespeichert werden und deren Metadaten ebenfalls mit Javers versioniert werden. Zusätzlich können sie Bilder haben, welche die Rücklaufrate im Erhebungszeitraum darstellen und ebenfalls in GridFS gespeichert werden. Manche Felder von Erhebungen (z.B. `description`) können Markdown zur Formatierung beinhalten.

Die Erfassung der Erhebungen und ihrer Attachments geschieht über das [Projektcockpit](https://dev.metadata.fdz.dzhw.eu/de/projects/gra2005) in einer [Eingabemaske](https://dev.metadata.fdz.dzhw.eu/de/surveys/sur-gra2005-sy1$/edit). Bei Veröffentlichung des Projektes entstehen, wie unter 1.1 beschrieben, Schattenkopien.

Der Code für das Erhebungsmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/surveymanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/surveymanagement

#### 1.2.2 [Instrumente](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/instrumentmanagement/domain/Instrument.html)
[Instrumente](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/instrumentmanagement/domain/Instrument.html), oder auch Erhebungsinstrumente, beschreiben das Werkzeug, mit dem die Daten des Datenpakets erhoben wurden. Ein Beispiel hierfür ist ein (Papier)-Fragebogen.

Ein Instrument kann in mehreren Erhebungen verwendet worden sein und mehrere Instrumente können in einer Erhebung verwendet worden sein. Instrumente werden mit Javers versioniert. Sie können Attachments haben, welche in GridFS gespeichert werden und deren Metadaten ebenfalls mit Javers versioniert werden. Manche Felder von Instrumenten können Markdown zur Formatierung beinhalten.

Die Erfassung der Instrumente und ihrer Attachments geschieht über das [Projektcockpit](https://dev.metadata.fdz.dzhw.eu/de/projects/gra2005) in einer [Eingabemaske](https://dev.metadata.fdz.dzhw.eu/de/instruments/ins-gra2005-ins1$/edit). Bei Veröffentlichung des Projektes entstehen, wie unter 1.1 beschrieben, Schattenkopien.

Der Code für das Erhebungsmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/instrumentmanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/instrumentmanagement

#### 1.2.3 [Fragen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/questionmanagement/domain/Question.html)
[Fragen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/questionmanagement/domain/Question.html) können Teil eines Instrumentes (z.B. Online- oder Papierfragebogen) sein.

Ein Instrument kann mehrere Fragen enthalten. Eine Frage gehört immer zu genau einem Instrument. Fragen können mehrere Bilder haben, auf welchen die Frage im Orginalfragebogen zu sehen ist. Diese Bilder werden in GridFS gespeichert.

Die Erfassung der Fragen und ihrer Bilder geschieht über Upload der Fragemetadaten im [Projektcockpit](https://dev.metadata.fdz.dzhw.eu/de/projects/gra2005). Die Erstellung der hochladbaren Fragemetadaten passiert mit dem R-Paket [`dzhw/questionMetadataPreparation`](https://github.com/dzhw/questionMetadataPreparation). Der genaue Prozess ist hier beschrieben:
https://github.com/dzhw/FDZ_Allgemein/wiki/Fragen-(Questions)

Bei Veröffentlichung des Projektes entstehen, wie unter 1.1 beschrieben, Schattenkopien der Fragen und ihrer Bilder.

Der Code für das Fragenmanagement im MDM befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/questionmanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/questionmanagement

#### 1.2.4 [Datensätze](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/datasetmanagement/domain/DataSet.html)
[Datensätze](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/datasetmanagement/domain/DataSet.html) beschreiben die analysierbaren Dateien (z.B. Stata-Files), die mit einem Datenpaket der Datennutzer:in zur Verfügung gestellt werden.

Ein Datensatz kann Daten aus mehreren Erhebungen enthalten und aus einer Erhebung können mehrere Datensätze resultieren. Datensätze werden mit Javers versioniert. Sie können Attachments haben, welche in GridFS gespeichert werden und deren Metadaten ebenfalls mit Javers versioniert werden. Der Datensatzreport (aka Codebook oder Variablenreport) ist eines dieser Attachments, welches automatisiert mit dem `dzhw/report-task` erzeugt werden kann. Manche Felder von Datensätzen können Markdown zur Formatierung beinhalten.

Die Erfassung der Datensätze und ihrer Attachments geschieht über das [Projektcockpit](https://dev.metadata.fdz.dzhw.eu/de/projects/gra2005) in einer [Eingabemaske](https://dev.metadata.fdz.dzhw.eu/de/data-sets/dat-gra2005-ds1$/edit) (siehe auch [hier](https://github.com/dzhw/FDZ_Allgemein/wiki/Datens%C3%A4tze-(Datasets))). Bei Veröffentlichung des Projektes entstehen, wie unter 1.1 beschrieben, Schattenkopien.

Der Code für das Datensatzmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/datasetmanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/datasetmanagement

#### 1.2.5 [Variablen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/variablemanagement/domain/Variable.html)
[Variablen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/variablemanagement/domain/Variable.html) beschreiben die Spalten in tabellarischen Datensätzen.

Ein Datensatz kann mehrere Variablen beinhalten. Eine Variable gehört dabei zu genau einem Datensatz und wurde in mehreren Erhebungen mit potentiell mehreren Fragen gemessen.

Die Erfassung der Variablen geschieht über Upload der Variablenmetadaten im [Projektcockpit](https://dev.metadata.fdz.dzhw.eu/de/projects/gra2005). Die Erstellung der hochladbaren Variablenmetadaten passiert mit dem R-Paket [`dzhw/variableMetadataPreparation`](https://github.com/dzhw/variableMetadataPreparation). Der genaue Prozess ist hier beschrieben:
https://github.com/dzhw/FDZ_Allgemein/wiki/Variablen-(Variables)

Der Code für das Variablenmanagement im MDM befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/variablemanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/variablemanagement

### 1.3 [Konzepte](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/conceptmanagement/domain/Concept.html)
[Konzepte](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/conceptmanagement/domain/Concept.html) beschreiben etwas, dass nicht direkt gemessen werden kann, wozu es aber ein Modell gibt, mit dem es gemessen werden kann. Beispielsweise ist das Konzept "Persönlichkeit" mit dem [Big Five](https://de.wikipedia.org/wiki/Big_Five_(Psychologie)) -Modell messbar.

Ein Konzept kann mit mehreren Fragen oder Instrumenten gemessen worden sein. Eine Frage kann mehrere Konzepte messen. Ein Instrument kann ebenfalls mehrere Konzepte messen. Konzepte werden mit Javers versioniert. Sie können Attachments haben, welche in GridFS gespeichert werden und deren Metadaten ebenfalls mit Javers versioniert werden. Manche Felder von Konzepten können Markdown zur Formatierung beinhalten.

Die Erfassung der Konzepte und ihrer Attachments geschieht über das [Projektcockpit](https://dev.metadata.fdz.dzhw.eu/de/projects/gra2005) in einer [Eingabemaske](https://dev.metadata.fdz.dzhw.eu/de/concepts/con-e4g6c2d3e4j9j9f5b1$/edit) (siehe auch [hier](https://github.com/dzhw/FDZ_Allgemein/wiki/Konzepte-(Concepts))). Da Konzepte projektübergreifend sind, gibt es von ihnen keine Schattenkopien. Sie werden in Fragen oder Instrumenten eines Projektes referenziert und damit sichtbar sobald ein solches Projekt veröffentlicht wird.

Der Code für das Konzeptmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/conceptmanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/conceptmanagement

### 1.4 [Publikationen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/relatedpublicationmanagement/domain/RelatedPublication.html)
[Publikationen](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/relatedpublicationmanagement/domain/RelatedPublication.html) beschreiben Artikel oder andere Veröffentlichungen zu unseren Daten- oder Analysepaketen.

Eine Publikation muss zu mindestens einem Datenpaket oder einem Analysepaket gehören. Aus einem Datenpaket können mehrere Publikationen resultieren. Aus einem Analysepaket kann maximal eine Publikation resultieren. Manche Felder von Publikationen können Markdown zur Formatierung beinhalten.

Die Erfassung der Publikationen geschieht in Citavi. Der daraus resultierende Excelexport kann über die GUI hochgeladen werden. Der Prozess ist hier beschrieben:
https://github.com/dzhw/fdz_related_publications/wiki

https://github.com/dzhw/metadatamanagement/wiki/Metadata-Import#related-publication-import

Da Publikationen projektübergreifend sind, gibt es von ihnen keine Schattenkopien. Sie referenzieren in Datenpakete oder Analysepakete von Projekten und werden damit sichtbar sobald ein solches Projekt veröffentlicht wird.

Der Code für das Publikationsmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/relatedpublicationmanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/relatedpublicationmanagement

### 1.5 [Analysepakete](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/analysispackagemanagement/domain/AnalysisPackage.html)
[Analysepakete](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/analysispackagemanagement/domain/AnalysisPackage.html), auch Skripte genannt, werden neben Datenpaketen der wissenschaftlichen Community vom FDZ zur Verfügung stellt. Public User können veröffentlichte Analysepakete über den Warenkorb im MDM beantragen.

Ein Projekt enthält maximal ein Analysepaket. Analysepakete werden mit Javers versioniert. Sie können Attachments haben, welche in GridFS gespeichert werden und deren Metadaten ebenfalls mit Javers versioniert werden. Ein Analysepaket kann mehrere Skripte enthalten, zu welchen ebenfalls jeweils ein Attachment gehören kann. Manche Felder von Analysepaketen (z.B. `description`) können Markdown zur Formatierung beinhalten.

Die Erfassung der Analysepakete und ihrer Attachments geschieht über das Projektcockpit in einer Eingabemaske. Bei Veröffentlichung des Projektes entstehen, wie unter 1.1 beschrieben, Schattenkopien. Zusätzlich wird bei Versionen größer oder gleich 1.0.0 eine DOI zu dem Analysepaket registriert (siehe auch 1.1).

Der Code für das Analysepaketmanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/analysispackagemanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/analysispackagemanagement

### 1.6 [Warenkorb (Order)](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/ordermanagement/domain/Order.html)
Public User können sich im MDM einen Warenkorb bestehend aus Datenpaketen und/oder Analysepaketen zusammenstellen. Dieser Warenkorb wird beim ersten Klick auf "Kostenlos beantragen" als [Order](https://dzhw.github.io/metadatamanagement/eu/dzhw/fdz/metadatamanagement/ordermanagement/domain/Order.html) gespeichert. Die User werden anschließend mit der Order-ID an das DLP (Dienstleistungsportal) weitergeleitet. Das DLP holt sich dann über die [REST-API](https://metadata.fdz.dzhw.eu/api/swagger-ui/index.html#/Order%20Resource) die entsprechende Order vom MDM, so dass der Beantragungsprozess im DLP starten kann.

Der Code für das Ordermanagement befindet sich in den folgenden fachlichen Slices:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement/ordermanagement
- Frontend: https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend/src/app/legacy/ordermanagement

### 1.6. Übersicht: Projekte, Pakete, Rollen
![grafik](https://user-images.githubusercontent.com/17981185/204769415-834f7d8d-e4bd-4f41-b659-4c8e27d6e0b5.png)


## 2. Welche Komponenten sind weiterzuentwickeln?
In diesem Abschnitt werden alle Komponenten beschrieben, die für das MDM entwickelt wurden und die somit für die Weiterentwicklung relevant sind. Das folgende Bild gibt eine grobe Übersicht.
![Architekturübersicht](images/architecture/overview.JPG)

> **Hinweis:** Das Bild ist veraltet (RabbitMQ entfernt, DOI-Registrierung bei DataCite statt da|ra, kein DLP Identity Provider). Siehe [[Architektur]].

Die folgenden Repos enthalten den Code der eigenentwickelten Komponenten.

### 2.1 [dzhw/metadatamanagement](https://github.com/dzhw/metadatamanagement)
Das Repo [`dzhw/metadatamanagement`](https://github.com/dzhw/metadatamanagement) ist das Hauptrepo des MDM und enthält sowohl das Frontend als auch das Backend des MDMs:
- Frontend (hybride Anwendung aus Angular 16 und AngularJS 1.8 mit AngularJS Material; der Großteil des Codes liegt unter `src/app/legacy`): https://github.com/dzhw/metadatamanagement/tree/development/mdm-frontend
- Backend (Java 25, Spring Boot 4, Spring MVC, Spring Security mit Spring Authorization Server, Spring Data Mongo): https://github.com/dzhw/metadatamanagement/tree/development/src/main/java/eu/dzhw/fdz/metadatamanagement

In den [Issues](https://github.com/dzhw/metadatamanagement/issues) findet sowohl das Management der [Scrum Backlog Items](https://github.com/dzhw/metadatamanagement/issues?q=is%3Aissue+is%3Aopen+label%3A%22type%3Abacklog+item%22), als auch das Tracking der [Bugs](https://github.com/dzhw/metadatamanagement/issues?q=is%3Aissue+is%3Aopen+label%3A%22type%3Abug%22) aller hier genannten Repos statt.

Die [README](https://github.com/dzhw/metadatamanagement#readme) beschreibt, welche Abhängigkeiten sich sowohl Frontend- als auch Backendentwickler auf ihrem Rechner installieren müssen, um das MDM weiterzuentwickeln.

[GitHub Actions](https://github.com/dzhw/metadatamanagement/actions) werden verwendet, um das Paket kontinuierlich zu testen und zu deployen (siehe [[CI Pipeline|CI-Pipeline]]). Früher wurden jede Nacht End-to-End-Tests ausgeführt, die das [Devsystem](https://dev.metadata.fdz.dzhw.eu) mit Hilfe des [Robotframeworks](https://robotframework.org/) und [Saucelabs](https://saucelabs.com/) aus Benutzersicht testen. Der nächtliche Lauf ist deaktiviert (der Workflow kann nur manuell gestartet werden), und die Tests werden seit 2021 nicht mehr gepflegt. Der Code für die E2E-Tests ist hier zu finden:
https://github.com/dzhw/metadatamanagement/tree/development/src/test/robotframework

Bei jedem Push von Commits werden durch GitHub Actions die JUnit-Tests des Backends ausgeführt. Sie nutzen [Testcontainers](https://testcontainers.com/), die MongoDB und Elasticsearch in Docker starten. Lokal wird daher ein laufender Docker-Daemon benötigt. Die Tests sind hier zu finden:
- Backend: https://github.com/dzhw/metadatamanagement/tree/development/src/test/java

Frontend-Unit-Tests (Jasmine/Karma) werden im Build nicht ausgeführt.

Abnahmetests durch FDZ-Mitarbeiter:innen finden auf dem [Testsystem](https://test.metadata.fdz.dzhw.eu) statt.

Grundsätzlich soll der Commit Flow von neuen Features wie folgt sein:
`feature-branch` -> `development` -> `test` -> `release` -> `master`

Kleinere Änderungen, von denen klar ist, dass sie bis zum Sprintende fertig werden, können auch direkt im `development`-Branch entwickelt werden. Der Branch `master` ist geschützt, das heißt, dass nur über Pull Requests Commits in diesen Branch eingespielt werden können.

Die Commits auf den Branches `development`, `test` und `master` werden durch [GitHub Actions](https://github.com/dzhw/metadatamanagement/actions) automatisch zur [Amazon Container Registry (ECR)](https://eu-central-1.console.aws.amazon.com/ecr/repositories/private/347729458675/dzhw/metadatamanagement?region=eu-central-1) mit entsprechenden Tags (z.B. `master=latest-prod`) gepusht. Damit stehen sie dem entsprechenden Fargate Cluster (siehe 3.1) zur Verfügung. Da die aktiven Tasks des Clusters beendet werden und mit dem jeweils aktuellsten Containerimage neu gestartet werden, sind die Änderungen auf dem entsprechenden Stage nach kurzer Downtime live.

Dokumentation für Benutzer:innen, die nicht beim FDZ arbeiten, wird durch [readthedocs](https://readthedocs.org/projects/metadatamanagement/) zur Verfügung gestellt. Die Quellen sind hier zu finden:
https://github.com/dzhw/metadatamanagement/tree/development/docs
Zusätzlich gibt es noch Benutzerdokumentation für FDZ-Mitarbeiter:innen, welche hier zu finden ist:
https://github.com/dzhw/FDZ_Allgemein/wiki/Strukturierte-Metadaten

Snyk stellt zwar Pull Requests für Updates zu den verwendeten Bibliotheken, dennoch sollten regelmäßig die Maven und Node Dependencies auf Updates überprüft werden:
```
mvn versions:display-dependency-updates
mvn versions:display-property-updates
npm outdated
```
Für Spring Boot Updates bietet es sich an, den [Spring Blog](https://spring.io/blog) bzw. die [Release Notes](https://github.com/spring-projects/spring-boot/releases) zu verfolgen. Updates sollten erst auf dem `development`-System eingespielt und dort getestet werden, bevor sie produktiv gehen.

#### 2.1.1 [dzhw/metadatamanagement-modelio](https://github.com/dzhw/metadatamanagement-modelio)
Das Repo [`dzhw/metadatamanagement-modelio`](https://github.com/dzhw/metadatamanagement-modelio) enthält das Domänenmodell (als UML-Klassendiagramm). Dieses wurde mit [Modelio 3.4.1](https://sourceforge.net/projects/modeliouml/files/3.4.1/) erstellt, welches nur unter Java 1.8 läuft.

#### 2.1.2 [dzhw/fdz-paginator](https://github.com/dzhw/fdz-paginator)
Das Repo [`dzhw/fdz-paginator`](https://github.com/dzhw/fdz-paginator) enthält einen mit AngularJS und AngularJS Material geschriebenen Paginator, welcher vom MDM verwendet wird, um Suchergebnisse seitenweise darzustellen.

[Github Actions](https://github.com/dzhw/fdz-paginator/actions) werden verwendet, um das Paket kontinuierlich zu testen. Beim Release einer neuen Version (Tag mit prefix "v" wird gepusht) wird das AngularJS Modul automatisch von [GitHub Actions](https://github.com/dzhw/fdz-paginaror/actions) bei [NPM](https://www.npmjs.com/package/fdz-paginator) veröffentlicht.

### 2.2 [dzhw/report-task](https://github.com/dzhw/report-task)
Das Repo [`dzhw/report-task` (früher `dzhw/dataset-report-task`)](https://github.com/dzhw/report-task) enthält den Code für den containerisierten Spring Cloud Task der Datensatzreports und Datenpaketübersichten erzeugt. Angemeldete MDM User können Taskinstanzen auf der Datenpaketdetailseite  bzw. auf der Datensatzdetailseite durch Klick auf den PDF-Button starten. Das MDM startet dann über die AWS Fargate API eine Taskinstanz. Der Task befüllt anschließend über die MDM-API ein Latex-Template und erzeugt daraus ein PDF, was dann über die MDM-API hochgeladen wird. Bei Beendigung des Tasks versendet das MDM eine E-Mail an den MDM User, der den Task gestartet hat.

Die [README](https://github.com/dzhw/report-task#readme) beschreibt, welche Abhängigkeiten sich Entwickler auf ihrem Rechner installieren müssen, um den Task weiterzuentwickeln.

Die Commits auf den Branches `development`, `test` und `master` werden durch [GitHub Actions](https://github.com/dzhw/report-task/actions) automatisch zur [Amazon Container Registry (ECR)](https://eu-central-1.console.aws.amazon.com/ecr/repositories/private/347729458675/dzhw/report-task?region=eu-central-1) mit entsprechenden Tags (z.B. `master=latest-prod`) gepusht. Damit stehen sie den entsprechenden MDM Stages zur Verfügung.

Grundsätzlich soll der Commit Flow von neuen Features wie folgt sein:
`feature-branch` -> `development` -> `test` -> `release` -> `master`

Kleinere Änderungen, von denen klar ist, dass sie bis zum Sprintende fertig werden, können auch direkt im `development`-Branch entwickelt werden. Der Branch `master` ist geschützt, das heißt, dass nur über Pull Requests Commits in diesen Branch eingespielt werden können.

### 2.3 [dzhw/variableMetadataPreparation](https://github.com/dzhw/variableMetadataPreparation)
Das Repo [`dzhw/variableMetadataPreparation`](https://github.com/dzhw/variableMetadataPreparation) enthält den Code für ein R-Paket, welches im geschützten Bereich genutzt wird, um aus Stata-Datensätzen Variablen-Metadaten zu extrahieren, die dann über den MDM-Client im [Projektcockpit](https://metadatamanagement.readthedocs.io/de/latest/03_ProjektCockpit.html) hochgeladen werden können.

Die [README](https://github.com/dzhw/variableMetadataPreparation#readme) beschreibt, welche Abhängigkeiten sich Entwickler auf ihrem Rechner installieren müssen, um das R-Paket weiterzuentwickeln. Zusätzlich wird hier beschrieben, wie das Deployment in den geschützten Bereich funktioniert.

[Github Actions](https://github.com/dzhw/variableMetadataPreparation/actions) werden verwendet, um das Paket kontinuierlich zu testen und um ein Build Artifact zusammenzustellen, welches in den geschützten Bereich kopiert werden kann. Wenn es neuere Versionen von den in der `DESCRIPTION` festgelegten R-Paketen gibt, schlägt der Build aktuell fehl. Dann müssen die aktuellen Versionen in die `DESCRIPTION` eingetragen werden.

Der Prozess aus Benutzersicht ist hier dokumentiert:
https://github.com/dzhw/FDZ_Allgemein/wiki/Variablen-(Variables)

### 2.4 [dzhw/questionMetadataPreparation](https://github.com/dzhw/questionMetadataPreparation)
Das Repo [`dzhw/questionMetadataPreparation`](https://github.com/dzhw/questionMetadataPreparation) enthält den Code für ein R-Paket, welches genutzt wird, um Frage-Metadaten zu erzeugen, die dann über den MDM-Client im [Projektcockpit](https://metadatamanagement.readthedocs.io/de/latest/03_ProjektCockpit.html) hochgeladen werden können.

Die [README](https://github.com/dzhw/questionMetadataPreparation#readme) beschreibt, welche Abhängigkeiten sich Entwickler auf ihrem Rechner installieren müssen, um das R-Paket weiterzuentwickeln. Zusätzlich wird hier beschrieben, wie das Deployment auf die Rechner der FDZ-Mitarbeiter:innen funktioniert.

[Github Actions](https://github.com/dzhw/questionMetadataPreparation/actions) werden verwendet, um das Paket kontinuierlich zu testen. Wenn es neuere Versionen von den in der `DESCRIPTION` festgelegten R-Paketen gibt, schlägt der Build aktuell fehl. Dann müssen die aktuellen Versionen in die `DESCRIPTION` eingetragen werden.

Der Prozess aus Benutzersicht ist hier dokumentiert:
https://github.com/dzhw/FDZ_Allgemein/wiki/Fragen-(Questions)

### 2.5 [dzhw/mdm-python-client](https://github.com/dzhw/mdm-python-client)
Das Repo [`dzhw/mdm-python-client`](https://github.com/dzhw/mdm-python-client) enthält den Code für ein Python-Paket, welches von der DZHW-Website (CMS Zope) genutzt, um veröffentlichte Datenpakete anzuzeigen. Der Client nutzt die MDM-API um sich die entsprechenden Metadaten zu holen.

[Github Actions](https://github.com/dzhw/mdm-python-client/actions) werden verwendet, um das Paket kontinuierlich zu testen.

Die [README](https://github.com/dzhw/mdm-python-client#readme) beschreibt, wie der Client zu installieren und zu verwenden ist. Die Readme ist auch bei [readthedocs](https://readthedocs.org/projects/mdm-python-client/) zu finden.

## 3. Welche Komponenten sind für den Betrieb relevant?

In diesem Abschnitt werden alle Komponenten beschrieben, die für den Betrieb des MDM relevant sind. Das folgende Bild gibt einen groben Überblick über die Komponenten, die für den Betrieb bei AWS relevant sind.
![Architecture](images/architecture/aws_components_overview.png)

***Zu beachten ist:***
1. Aktuell wird ein OpenID Connect Identity Provider mit dem DLP realisiert. Dieser ist in der Übersicht nicht vorhanden.
2. Der `dataset-report-task` heißt mittlerweile `report-task`
3. Die folgenden Komponenten sind hier nicht abgebildet: Seo4Ajax, Google Search Console, Matomo, Uptimerobot

Eine Erläuterung der Systemarchitektur und wie es zu dieser gekommen ist, befindet sich [hier](https://github.com/dzhw/metadatamanagement/wiki/Architektur).

### 3.1 AWS
Alle AWS Ressourcen des MDMs befinden sich in dem Account `347729458675 (dzhw-mdm-on-aws-pxxx7)`. Anmeldung in der AWS Console geschieht im Account `940499203403 (dzhw-user-management-pxxx1)`, weil hier das Identity und Accessmanagement gemacht wird. Anschließend muss man in die Rolle Admin (`arn:aws:iam::347729458675:role/Admin`) im MDM Account wechseln. Für die AWS CLI legt man sich am besten ein Profil `mdm` an, mit dem man in dem MDM Account arbeiten kann. Dieses wird auch von Terraform verwendet (`~/.aws/config`):
```
[default]
region = eu-central-1
output = json

[profile mdm]
region = eu-central-1
role_arn = arn:aws:iam::347729458675:role/Admin
source_profile = default
```

Das MDM besteht hauptsächlich aus drei Fargate ([ECS](https://eu-central-1.console.aws.amazon.com/ecs/home?region=eu-central-1#/clusters)) Clustern (jeweils einer für dev, test und prod) und einem Application Load Balancer, der das SSL-Offloading macht und je nach Domäne (dev.metadata.fdz.dzhw.eu, test.metadata.fdz.dzhw.eu, metadata.fdz.dzhw.eu und www.metadata.fdz.dzhw.eu) Anfragen an den Service `metadatamanagement` in dem jeweiligen Fargate Cluster weiterleitet. Der Service `metadatamanagement` besteht aus drei Taskinstanzen (sollte eine abstürzen, wird automatisch eine weitere gestartet), auf die die Anfragen Round-Robin verteilt werden. In der Taskdefinition (z.B. `metadatamanagement-dev-web`) wird festgelegt mit welchen Umgebungsvariablen und welchen Parametern (z.B. CPU, Memory) das Containerimage aus der [AWS ECR](https://eu-central-1.console.aws.amazon.com/ecr/repositories/private/347729458675/dzhw/metadatamanagement?region=eu-central-1) instanziiert wird. Die Umgebungsvariablen enthalten dabei die Verbindungsdaten zu den benötigten externen Diensten (AWS SES, Scalegrid, elastic, DataCite, da|ra PID).

Zusätzlich gibt es noch einen Service `metadatamanagement-worker`, der eine weitere Instanz des selben Containers enthält, der aber keine Webanfragen bekommt, sondern Hintergrundaufgaben erledigt. Dazu erhält dieser Container eine Taskdefinition (z.B. `metadatamanagement-dev-worker`) in der die Umgebungsvariable `cf_instance_index=0` gesetzt wird. Die Webcontainer haben die Umgebungsvariable `cf_instance_index=2`.

Zusätzlich zu den genannten Containerinstanzen können zur Laufzeit noch Instanzen des Containerimages [`dzhw/report-task`](https://eu-central-1.console.aws.amazon.com/ecr/repositories/private/347729458675/dzhw/report-task?region=eu-central-1) erzeugt werden. Diese Instanzen sind kurzlebig, erhalten keine HTTP-Anfragen und werden auch über eine Taskdefinition (z.B. `report-task-dev`) konfiguriert.

Die Firma tecracer ist unser AWS Reseller und schickt monatlich eine Rechnung über ***alle*** vom DZHW verwendeten Ressourcen. Diese Rechnung muss nach Aufforderung von der Buchhaltung aufgesplittet werden, damit die einzelnen Posten sachlich richtig gezeichnet werden können. Hier ein Beispiel:
 - [Rechnung](files/Beleg_7021001089_Aufsplittung.xlsx)
 - [Aufsplittung](files/7021001089_tecRacer_GmbH_AWS-2021-009033.pdf) 
 - Kontakt zu tecracer über aws-support@tecracer.de   

#### 3.1.1 Terraform
Alle AWS Ressourcen werden mit [Terraform](https://www.terraform.io/) verwaltet. Das entsprechende Terraform Root Modul ist hier zu finden:
https://github.com/dzhw/metadatamanagement/tree/development/terraform

Für den lokalen Start von Terraform mit `terraform init` muss ein Access Key als lokale Umgebungsvariable hinterlegt werden. Access Keys können für den Nutzer `terraform` über die IAM Konsole erstellt werden. Der `terraform` Nutzer verfügt über alle notwendigen Berechtigungen.
```
export AWS_ACCESS_KEY_ID="your access key id"
export AWS_SECRET_ACCESS_KEY="your access key"
```

Um `terraform plan` bzw. `terraform apply` ausführen zu können, muss in das lokale Verzeichnis noch folgende Datei kopiert werden, die die Zugangsdaten zu den externen Diensten, sowie andere sensible Daten enthält:
```
s3://metadatamanagement-private/sensitive_variables.tf
```

Das anschließende Ausführen von `terraform plan` führt die auszuführenden Änderungen in einer Übersicht auf. Mit `terraform apply` wird entweder der zuvor angelegte Plan ausgeführt oder ein neuer Plan erstellt und dieser ausgeführt. Die Ausführung muss bestätigt werden. Die Ausführung aktualisiert den terraform state und legt eine neue Version der `sensitive_variables.tf` im Bucket ab.

Der terraform state liegt hier:
```
s3://metadatamanagement-private/terraform.tfstate
```

Anschließend ist eine Aktualisierung der entsprechenden Aufgaben und ein Neustart der betreffenden Container erforderlich. Beides ist über den [Amazon Elastic Container Service](https://eu-central-1.console.aws.amazon.com/ecs/v2/home?region=eu-central-1) möglich.

### 3.2 MongoDB (scalegrid)
MongoDB ist unser primärer Datenstore, d.h. die Domänenobjekte und sonstige Daten werden hier persistiert. Es gibt jeweils eine Collection für die oben erwähnten Domänenobjekte. Zusätzlich gibt es noch Collections von [Javers (prefix `jv`)](https://javers.org/) für die Objektversionierung, sowie Collections für das User-/Identitymanagement und für Hintergrundaufgaben (Queues und Tasks). GridFS wird ebenfalls genutzt zur Speicherung sogenannter "Attachments" an den Domänenobjekten. Indices werden von der Anwendung (`dzhw/metadatamanagement`) gesetzt.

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

### 3.4 CloudAMQP (Message Broker, RabbitMQ) – entfernt
Der Message Broker und die WebSocket-Nachrichten an alle Benutzer:innen (Benutzer:innenverwaltung -> oranger Papierflieger) wurden entfernt. CloudAMQP wird nicht mehr benötigt.

### 3.5 DataCite
DataCite ist der Dienst, bei dem das MDM eine DOI (Digital Object Identifier) für veröffentlichte Datenpaket- und Analysepaketversionen zusammen mit einigen Metadaten registriert (`DataCiteService`, JSON-REST-API). Details dazu finden sich hier:
[[Metadata and DOI registration at DataCite|Metadata-and-DOI-registration-at-DataCite]]

Lokale Entwicklersysteme sowie das Dev- und Testsystem registrieren DOIs mit dem Test-Präfix `10.83079`. Das Produktivsystem nutzt das Präfix `10.21249` (siehe `DoiBuilder`). Die Verbindungsdaten werden über die Umgebungsvariablen `DATACITE_ENDPOINT`, `DATACITE_USERNAME` und `DATACITE_PASSWORD` gesetzt.

Zugangsdaten sind unter `s3://metadatamanagement-private/sensitive_variables.tf` zu finden.

#### 3.5.1 da|ra (PID-Registrierung für Variablen)
da|ra wird nur noch für die Registrierung von PIDs für Variablen verwendet (`DaraPidClientService`, siehe [[PID Registration|PID-Registration]]). Die Funktion ist auf local, dev und test aktiv und **in Produktion deaktiviert** (`metadatamanagement.dara-pid.enabled: false` in `application-prod.yml`). Die Verbindungsdaten werden über `DARA_PID_ENDPOINT`, `DARA_PID_USERNAME` und `DARA_PID_PASSWORD` gesetzt.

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
|DataCite Health|https://metadata.fdz.dzhw.eu/management/health/dataCite |
|Elasticsearch Health|https://metadata.fdz.dzhw.eu/management/health/elasticsearch
|Index HTML|https://metadata.fdz.dzhw.eu |
|Info (no SSL)|http://metadata.fdz.dzhw.eu/management/info |
|Mail Health|https://metadata.fdz.dzhw.eu/management/health/mail |
|Mongo Health| https://metadata.fdz.dzhw.eu/management/health/mongo |
|Seo4Ajax Health| https://metadata.fdz.dzhw.eu/management/health/seo4Ajax |

Hinweis: Den früheren Endpoint `/management/health/dara` gibt es nicht mehr. Ein entsprechender Monitor in Uptimerobot muss auf `/management/health/dataCite` umgestellt werden. Zusätzlich gibt es `/management/health/daraPid` für die PID-Registrierung von Variablen.

### 3.11 Docker Hub
Aktuell nutzen wir Docker Hub nicht mehr, sondern nutzen [Amazon ECR (Elastic Container Registry)](https://eu-central-1.console.aws.amazon.com/ecr/repositories?region=eu-central-1) zum deployen unserer container images (`dzhw/metadatamanagement` und `dzhw/report-task`). Es gibt allerdings noch die Organisation DZHW bei Docker Hub:
https://hub.docker.com/orgs/dzhw
