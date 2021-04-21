<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

	- [Introduction](#introduction)
	- [When does the MDM send metadata to da|ra? When does it register a DOI?](#when-does-the-mdm-send-metadata-to-dara-when-does-it-register-a-doi)
	- [Which metadata does the MDM send to da|ra?](#which-metadata-does-the-mdm-send-to-dara)
	- [Required fields](#required-fields)
	- [Where can I find the current Metadata Schema of da|ra?](#where-can-i-find-the-current-metadata-schema-of-dara)
	- [Where can I find the specification of the additional restrictions introduced by the VerbundFDB?](#where-can-i-find-the-specification-of-the-additional-restrictions-introduced-by-the-verbundfdb)

<!-- /TOC -->

## Introduction
This document describes how the MDM uses the [da|ra][] API to publish its metadata and to register a DOI (Digital Object Identifier) for each of its data package versions.

The VerbundFDB harvests the published metadata from da|ra in order to make it available in its [data search](https://www.forschungsdaten-bildung.de/studienliste.php?la=de). It has therefore introduced some additional restrictions to the metadata schema of da|ra. These restrictions are also described in this document.

## When does the MDM send metadata to da|ra? When does it register a DOI?
The MDM sends metadata of a data package to [da|ra][] in case of the following events:
1. Non-beta release of a data package (version >= 1.0.0):
In this case the metadata of a data package version is sent to [da|ra][] for the first time. Therefore a new DOI ( `10.21249/DZHW:{projectId}:{version}`) is registered at [DataCite][] by [da|ra][].
2. Re-release of a data package (version >= 1.0.0):
In this case the metadata at [da|ra][] is updated (overwritten).
3. Related publications of a data package have changed:
In this case the metadata at [da|ra][] is updated (overwritten).
4. Data package version (aka shadow copy) has been hidden:
In this case the metadata at is updated (overwritten) and the data package is marked as unavailable at [da|ra][].

## Which metadata does the MDM send to da|ra?
In each of the above cases a complete XML document is sent to [da|ra][]. The current template for the XML document can be found [here](https://github.com/dzhw/metadatamanagement/blob/development/src/main/resources/templates/dara/register.xml.tmpl).

The following table describes the mapping from the MDM domain model to da|ra's XML schema. It also shows which XML elements have further restrictions introduced by the VerbundFDB.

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

## Required fields
remove this paragraph

It is necessary that some required fields for an registration or update are given in the xml upload:
  * Genereller Ressourcentyp
  * Titel
  * Creator
  * Person
  * Institution
  * URL
  * Veröffentlichungsdatum
  * Verfügbarkeit (kontrolliert)

## Where can I find the current Metadata Schema of da|ra?
The metadata XML schema is best described [here](files/dara_specification.pdf). A short description of the da|ra web service API can be found [here](files/dara_API.pdf).

Further documentation like examples and controlled vocabularay is available at [da|ra](https://www.da-ra.de/downloads).

## Where can I find the specification of the additional restrictions introduced by the VerbundFDB?
The additional restrictions introduced by the VerbundFDB (aka kernset) are described [here](files/kernset_verbundfdb.pdf).

[da|ra]: https://www.da-ra.de/
[DataCite]: https://datacite.org/
