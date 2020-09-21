## General Information about the da|ra DOI Registration

The following image shows the process of a dara DOI Registration and how someone can access the doi metadata. For more detailed information take a look into the two pdf files in the section "da|ra Webservice (API)": https://www.da-ra.de/de/technische-informationen/doi-registrierung/#c948

![dara DOI Registration](images/dara-registration.png)

## Required fields
It is necessary that some required fields for an registration or update are given in the xml upload:
  * Genereller Ressourcentyp
  * Titel
  * Creator
  * Person
  * Institution
  * URL
  * Veröffentlichungsdatum
  * Verfügbarkeit (kontrolliert)

Here is an XML for a DOI Registration with just the required field for Version 4.0:
[Minimum Registration Example (just required field)](examples/dara/registration_minimum.xml)

## All fields Mapping
|Dara sequence|dara Property|MDM Field|MDM derived from ... |dara Appendix|
|:---|:---|:---|:---|:---|
|1|resouceType|---|---|4.1.1|
|3.1|resourceIdentifier|dataPackage.doi|---|---|
|3.2|currentVersion|release.version|---|---|
|4.1.1|language|---|Given by I18nString|---|---|
|4.1.2|titleName|dataPackage.title|---|---|
|7.1.1.1|firstName|dataPackage.projectContributors.firstName|---|---|
|7.1.1.2|middleName|dataPackage.projectContributors.middleName|---|---|
|7.1.1.3|lastName|dataPackage.projectContributors.lastName|---|---|
|7.1.2.1|institutionName|dataPackage.institution|---|---|
|8.1.|dataUrl|---|Prod. URL + dataPackage.id|---|
|9|doiProposal|dataPackage.doi|---|---|
|10.1|date|release.date|---|---|
|13.1|availabilityControlled|---|---|4.1.3|
|20.1.1|language|---|Given by I18nString|---|
|20.1.2|freetext|dataPackage.description|---|---|
|20.1.3|type|---|---|4.1.4|
|22.1.1|language|---|Given by I18nString|---|
|22.1.2|sampled|survey.population*|---|---|
|23.1.1|language|---|Given by I18nString|---|
|23.1.2|method|survey.sample*|---|---|
|24.1.1.1.1|date|survey.fieldPeriod.start|---|---|
|24.1.1.2.1|date|survey.fieldPeriod.end|---|---|
|27.1.2.1|institutionName|dataPackage.sponsor|---|---|
|28.1.2.1.1|language|---|Given by I18nString|---|
|28.1.2.1.2|freeText|survey.surveyMethod|---|---|
|29.1.2|unitType|---|---|4.1.8|
|29.1.3|numberUnits|numberOfObservations|---|---|
|29.1.4|numberVariables|---|Database Call|---|
|29.1.6.1.1|name|subDataSet.name|---|---|
|32.1.2.1|freeText|publications.sourceReference|---|---|

* *Not working. Only unique Language Tags allowed


## POST and GET Example

### POST Example
https://www.da-ra.de/dara/study/importXML?registration=true

RequestHeader needs the UTF-8 Content-Type

RequestBody needs the XML

### GET Example
DOI:10.4232/10.mdsdoc.3.1

https://www.da-ra.de/dara/api/metadata?doi=10.4232/10.mdsdoc.3.1

## Further Information
You can find the dara.xsd schema and more information (Version 3.1) about the fields (Kurzbeschreibungen (pdf)) here: https://www.da-ra.de/de/technische-informationen/doi-registrierung/#c879

Take a look into the Beta documentation for Version 4.0 (last Update: 18. October 2017):
https://www.da-ra.de/en/technical-information/test-dara-40/

## Notices and Information of the da|ra 4.0 Workshop
[[dara 4.0 Workshop Notices and Information]]
