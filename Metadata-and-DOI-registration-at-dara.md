<h2> Introduction </h2>

This document describes how the MDM uses the [da|ra][] API to publish its metadata and to register a DOI (Digital Object Identifier) for each of its data package versions.

The VerbundFDB harvests the published metadata from da|ra in order to make it available in its [data search](https://www.forschungsdaten-bildung.de/studienliste.php?la=de). It has therefore introduced some additional restrictions to the metadata schema of da|ra. These restrictions are also described in this document.

Following questions are answered in this document:

<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [When does the MDM send metadata to da|ra? When does it register a DOI?](#when-does-the-mdm-send-metadata-to-dara-when-does-it-register-a-doi)
- [Which metadata does the MDM send to da|ra?](#which-metadata-does-the-mdm-send-to-dara)
- [Where can I find the current metadata schema of da|ra?](#where-can-i-find-the-current-metadata-schema-of-dara)
- [Where can I find the specification of the additional restrictions introduced by the VerbundFDB?](#where-can-i-find-the-specification-of-the-additional-restrictions-introduced-by-the-verbundfdb)

<!-- /TOC -->

## When does the MDM send metadata to da|ra? When does it register a DOI?
The MDM sends metadata of a data package to [da|ra][] in case of the following events:
1. Non-beta release of a data package (version >= 1.0.0):<br>
In this case the metadata of a data package version is sent to [da|ra][] for the first time. Therefore a new DOI ( `10.21249/DZHW:${projectId}:${version}`) is registered at [DataCite][] by [da|ra][].
2. Re-release of a data package (version >= 1.0.0):<br>
In this case the metadata at [da|ra][] is updated (overwritten).
3. Related publications of a data package have changed:<br>
In this case the metadata at [da|ra][] is updated (overwritten).
4. Data package version (aka shadow copy) has been hidden:<br>
In this case the metadata at is updated (overwritten) and the data package is marked as not available at [da|ra][].

## Which metadata does the MDM send to da|ra?
In each of the above cases a complete XML document is sent to [da|ra][]. The current template for the XML document can be found [here](https://github.com/dzhw/metadatamanagement/blob/development/src/main/resources/templates/dara/register.xml.tmpl).

The following table describes the mapping from the MDM domain model to da|ra's XML schema. It also shows which XML elements have further restrictions introduced by the VerbundFDB.

|da\|ra sequence|da\|ra property|MDM property|MDM computed from ... |da\|ra restrictions (controlled vocabulary)|VerbundFDB restrictions (controlled vocabulary)|
|:---|:---|:---|:---|:---|:---|
|1|resouceType|---|constant: Dataset|mandatory ([Appendix][] 4.1.1)|mandatory|
|2.1|resouceTypeFree.&shy;typeName|---|dataPackage.&shy;surveys[].&shy;dataType in en and de|---|mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/5c4748e0-bcaa-c3c3-e5af-dd481fddbf0c))|
|3.1|resourceIdentifier|---|dzhw:${dataAcquisitionProject.&shy;masterId}:1.0.0|mandatory|---|
|3.2|currentVersion|dataAcquisitionProject.&shy;release.&shy;version|---|---|---|
|4.1.2|title.&shy;titleName|dataPackage.&shy;title in en and de|---|mandatory|mandatory|
|7.1.1.1|creator.&shy;person.&shy;firstName|dataPackage.&shy;projectContributors[].&shy;firstName|---|mandatory|mandatory|
|7.1.1.2|creator.&shy;person.&shy;middleName|dataPackage.&shy;projectContributors[].&shy;middleName|---|---|
|7.1.1.3|creator.&shy;person.&shy;lastName|dataPackage.&shy;projectContributors[].&shy;lastName|---|mandatory|mandatory|
|7.1.2.1|creator.&shy;institution.&shy;institutionName|dataPackage.&shy;institutions[]|---|---|
|8.1|dataUrl|---|https://metadata.fdz.dzhw.eu/de/data-packages/${dataPackage.masterId}?version=${dataAcquisitionProject.&shy;release.&shy;version}|mandatory|mandatory|
|9|doiProposal|---|DZHW:${projectId}:${version}|mandatory|mandatory|
|10.1|publicationDate.&shy;date|dataAcquisitionProject.&shy;release.&shy;firstDate|---|mandatory|mandatory|
|13.1|availability.&shy;availabilityType|---|---|mandatory ([Appendix][] 4.1.3)|mandatory|
|13.2|availability.&shy;availabilityFree|---|constant: "Beantragung notwendig unter..." in de and en|---|mandatory|
|16.1.1|alternativeID.&shy;identifier|---|constant: 1|---|mandatory|
|16.1.2|alternativeID.&shy;type|---|constant: VerbundFDB|---|mandatory|
|19|freeKeywords|---|dataPackage.&shy;tags in de and en|---|mandatory|
|20.1.2|description.&shy;freetext|dataPackage.&shy;description in de and en|---|---|mandatory|
|20.1.3|description.&shy;type|---|constant: Abstract|[Appendix][] 4.1.4|mandatory (constant: Abstract)|
|21.1.1|geographicCoverage.&shy;geographicCoverageControlled|---|deduplicated(dataPackage.&shy;surveys[].&shy;population.&shy;geographicCoverages[]).&shy;country|---|mandatory if 21.1.2.1 empty (country code)|
|21.1.2.1|geographicCoverage.&shy;geographicCoveragesFree.&shy;geographicCoverageFree.&shy;freeText|---|deduplicated(dataPackage.&shy;surveys[].&shy;population.&shy;geographicCoverages[]).&shy;description in de and en|---|mandatory if 21.1.1 empty|
|22.1.2|universe.&shy;sampled|---|html list of dataPackage.&shy;surveys[].&shy;population.&shy;description in de and en, survey.&shy;title is used as title of each list item|---|mandatory|
|23.1.2|sampling.&shy;method|---|semicolon seperated list of dataPackage.&shy;surveys[].&shy;sample|---|mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/1d791cc7-6d8d-dd35-b1ef-0eec9c31bbb5))|
|24.1.1.1|temporalCoverage.&shy;temporalCoverageFormal.&shy;startDate|dataPackage.&shy;surveys[].&shy;fieldPeriod.&shy;start|---|---|mandatory|
|24.1.1.2|temporalCoverage.&shy;temporalCoverageFormal.&shy;enDate|dataPackage.&shy;surveys[].&shy;fieldPeriod.&shy;end|---|---|mandatory|
|24.1.2.1.2|temporalCoverage.&shy;temporalCoverageFree.&shy;freetext|dataPackage.&shy;surveys[].&shy;title in de and en|---|---|---|
|25.1.1|timeDimension.&shy;timeDimensionType|---|dataPackage.&shy;surveyDesign|[Appendix][] 4.1.5|mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/56cc4164-6731-7d54-c97f-ad9bd24bf1b7))|
|26.1.1.1|contributor.&shy;person.&shy;firstName|dataPackage.&shy;dataCurators[].&shy;firstName|---|---|---|
|26.1.1.2|contributor.&shy;person.&shy;firstName|dataPackage.&shy;dataCurators[].&shy;middleName|---|---|---|
|26.1.1.3|contributor.&shy;person.&shy;firstName|dataPackage.&shy;dataCurators[].&shy;lastName|---|---|---|
|26.1.1.4|contributor.&shy;person.&shy;contributorType|---|constant: DataCurator|[Appendix][] 4.1.6|---|
|26.1.2.1|contributor.&shy;institution.&shy;institutionName|---|constant: FDZ-DZHW|---|mandatory|
|26.1.2.2|contributor.&shy;institution.&shy;contributorType|---|constant: Distributor|[Appendix][] 4.1.6|mandatory (Distributor)|
|27.1.2.1|fundingReference.&shy;institution.&shy;institutionName|dataPackage.&shy;sponsor.&shy;de if available else en|---|---|---|
|28.1.1|collectionMode.&shy;collectionModeType|---|one entry per dataPackage.&shy;surveys[].&shy;instruments[].&shy;type mapped to cv| [Appendix][] 4.1.7 | mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/a1fb802d-6075-d123-1f26-6eb9f20d9984))|
|28.1.2.1.2|collectionMode.&shy;collectionModeFree.&shy;freetext|---|dataPackage.&shy;surveys[].&shy;title: dataPackage.&shy;surveys[].&shy;surveyMethod in de and en|---|---|
|29.1.2|dataSet.&shy;unitType|---|constant: Individual |[Appendix][] 4.1.8|---|
|29.1.3|dataSet.&shy;numberUnits|dataPackage.&shy;dataSets[].&shy;subDataSets[].&shy;numberOfObservations|---|---|---|
|29.1.4|dataSet.&shy;numberVariables|---|dataPackage.&shy;dataSets[].&shy;variables[].&shy;length|---|---|
|29.1.6.1.1|dataSet.&shy;files.&shy;file.&shy;name|dataPackage.&shy;dataSets[].&shy;subDataSets[].&shy;name|---|---|---|
|30.1.2|note.&shy;text|dataPackage.&shy;annotations in de and en|additionally in de: Erhebungseinheit dataPackage.&shy;surveys[].&shy;population.&shy;unit (semicolon seperated)|---|mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/94d1ae4f-a441-c728-4a03-adb0eb4604af))|
|31.1.1|relation.&shy;identifier|---|if available, DOI of previous version|---|---|
|31.1.2|relation.&shy;identifierType|---|constant: DOI |---|---|
|31.1.3|relation.&shy;relationType|---|constant: IsNewVersionOf|[Appendix][] 4.1.9|---|
|32.1.2.1|publication.&shy;unstructuredPublication.&shy;freetext|dataPackage.&shy;publications[].&shy;sourceReference|---|---|---|

## Where can I find the current metadata schema of da|ra?
The metadata XML schema is best described [here](files/dara_specification.pdf). A short description of the da|ra web service API can be found [here](files/dara_API.pdf).

Further documentation like examples and controlled vocabularay is available at [da|ra](https://www.da-ra.de/downloads).

## Where can I find the specification of the additional restrictions introduced by the VerbundFDB?
The additional restrictions introduced by the VerbundFDB (aka kernset) are described [here](files/kernset_verbundfdb.pdf).

[da|ra]: https://www.da-ra.de/
[DataCite]: https://datacite.org/
[Appendix]: files/dara_specification.pdf
