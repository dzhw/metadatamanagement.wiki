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

|<sub>da\|ra sequence</sub>|da\|ra property|MDM property|MDM computed from ... |da\|ra restrictions (controlled vocabulary)|VerbundFDB restrictions (controlled vocabulary)|
|:---|:---|:---|:---|:---|:---|
|<sub>1</sub>|resouceType|---|constant: Dataset|mandatory ([Appendix][] 4.1.1)|mandatory|
|<sub>2.1</sub>|resouceTypeFree.&shy;typeName|---|dataPackage.&shy;surveys[].&shy;dataType in en and de|---|mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/5c4748e0-bcaa-c3c3-e5af-dd481fddbf0c))|
|<sub>3.1</sub>|resourceIdentifier|---|dzhw:${dataAcquisitionProject.&shy;masterId}:1.0.0|mandatory|---|
|<sub>3.2</sub>|currentVersion|dataAcquisitionProject.&shy;release.&shy;version|---|---|---|
|<sub>4.1.2</sub>|title.&shy;titleName|dataPackage.&shy;title in en and de|---|mandatory|mandatory|
|<sub>7.1.1.1</sub>|creator.&shy;person.&shy;firstName|dataPackage.&shy;projectContributors[].&shy;firstName|---|mandatory|mandatory|
|<sub>7.1.1.2</sub>|creator.&shy;person.&shy;middleName|dataPackage.&shy;projectContributors[].&shy;middleName|---|---|
|<sub>7.1.1.3</sub>|creator.&shy;person.&shy;lastName|dataPackage.&shy;projectContributors[].&shy;lastName|---|mandatory|mandatory|
|<sub>7.1.2.1</sub>|creator.&shy;institution.&shy;institutionName|dataPackage.&shy;institutions[]|---|---|
|<sub>8.1</sub>|dataUrl|---|Prod URL of data package version|mandatory|mandatory|
|<sub>9</sub>|doiProposal|---|DZHW:${projectId}:${version}|mandatory|mandatory|
|<sub>10.1</sub>|publicationDate.&shy;date|dataAcquisitionProject.&shy;release.&shy;firstDate|---|mandatory|mandatory|
|<sub>13.1</sub>|availability.&shy;availabilityType|---|---|mandatory ([Appendix][] 4.1.3)|mandatory|
|<sub>13.2</sub>|availability.&shy;availabilityFree|---|constant: "Beantragung notwendig unter..." in de and en|---|mandatory|
|<sub>16.1.1</sub>|alternativeID.&shy;identifier|---|constant: 1|---|mandatory|
|<sub>16.1.2</sub>|alternativeID.&shy;type|---|constant: VerbundFDB|---|mandatory|
|<sub>19</sub>|freeKeywords|---|dataPackage.&shy;tags in de and en|---|mandatory|
|<sub>20.1.2</sub>|description.&shy;freetext|dataPackage.&shy;description in de and en|---|---|mandatory|
|<sub>20.1.3</sub>|description.&shy;type|---|constant: Abstract|[Appendix][] 4.1.4|mandatory (constant: Abstract)|
|<sub>21.1.1</sub>|geographicCoverage.&shy;geographicCoverageControlled|---|deduplicated(dataPackage.&shy;surveys[].&shy;population.&shy;geographicCoverages[]).&shy;country|---|mandatory if 21.1.2.1 empty (country code)|
|<sub>21.1.2.1</sub>|geographicCoverage.&shy;geographicCoveragesFree.&shy;geographicCoverageFree.&shy;freeText|---|deduplicated(dataPackage.&shy;surveys[].&shy;population.&shy;geographicCoverages[]).&shy;description in de and en|---|mandatory if 21.1.1 empty|
|<sub>22.1.2</sub>|universe.&shy;sampled|---|html list of dataPackage.&shy;surveys[].&shy;population.&shy;description in de and en, survey.&shy;title is used as title of each list item|---|mandatory|
|<sub>23.1.2</sub>|sampling.&shy;method|---|semicolon seperated list of dataPackage.&shy;surveys[].&shy;sample|---|mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/1d791cc7-6d8d-dd35-b1ef-0eec9c31bbb5))|
|<sub>24.1.1.1</sub>|temporalCoverage.&shy;temporalCoverageFormal.&shy;startDate|dataPackage.&shy;surveys[].&shy;fieldPeriod.&shy;start|---|---|mandatory|
|<sub>24.1.1.2</sub>|temporalCoverage.&shy;temporalCoverageFormal.&shy;enDate|dataPackage.&shy;surveys[].&shy;fieldPeriod.&shy;end|---|---|mandatory|
|<sub>24.1.2.1.2</sub>|temporalCoverage.&shy;temporalCoverageFree.&shy;freetext|dataPackage.&shy;surveys[].&shy;title in de and en|---|---|---|
|<sub>25.1.1</sub>|timeDimension.&shy;timeDimensionType|---|dataPackage.&shy;surveyDesign|[Appendix][] 4.1.5|mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/56cc4164-6731-7d54-c97f-ad9bd24bf1b7))|
|<sub>26.1.1.1</sub>|contributor.&shy;person.&shy;firstName|dataPackage.&shy;dataCurators[].&shy;firstName|---|---|---|
|<sub>26.1.1.2</sub>|contributor.&shy;person.&shy;firstName|dataPackage.&shy;dataCurators[].&shy;middleName|---|---|---|
|<sub>26.1.1.3</sub>|contributor.&shy;person.&shy;firstName|dataPackage.&shy;dataCurators[].&shy;lastName|---|---|---|
|<sub>26.1.1.4</sub>|contributor.&shy;person.&shy;contributorType|---|constant: DataCurator|[Appendix][] 4.1.6|---|
|<sub>26.1.2.1</sub>|contributor.&shy;institution.&shy;institutionName|---|constant: FDZ-DZHW|---|mandatory|
|<sub>26.1.2.2</sub>|contributor.&shy;institution.&shy;contributorType|---|constant: Distributor|[Appendix][] 4.1.6|mandatory (Distributor)|
|<sub>27.1.2.1</sub>|fundingReference.&shy;institution.&shy;institutionName|dataPackage.&shy;sponsor.&shy;de if available else en|---|---|---|
|<sub>28.1.1</sub>|collectionMode.&shy;collectionModeType|---|one entry per dataPackage.&shy;surveys[].&shy;instruments[].&shy;type mapped to cv| [Appendix][] 4.1.7 | mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/a1fb802d-6075-d123-1f26-6eb9f20d9984))|
|<sub>28.1.2.1.2</sub>|collectionMode.&shy;collectionModeFree.&shy;freetext|---|dataPackage.&shy;surveys[].&shy;title: dataPackage.&shy;surveys[].&shy;surveyMethod in de and en|---|---|
|<sub>29.1.2</sub>|dataSet.&shy;unitType|---|constant: Individual |[Appendix][] 4.1.8|---|
|<sub>29.1.3</sub>|dataSet.&shy;numberUnits|dataPackage.&shy;dataSets[].&shy;subDataSets[].&shy;numberOfObservations|---|---|---|
|<sub>29.1.4</sub>|dataSet.&shy;numberVariables|---|dataPackage.&shy;dataSets[].&shy;variables[].&shy;length|---|---|
|<sub>29.1.6.1.1</sub>|dataSet.&shy;files.&shy;file.&shy;name|dataPackage.&shy;dataSets[].&shy;subDataSets[].&shy;name|---|---|---|
|<sub>30.1.2</sub>|note.&shy;text|dataPackage.&shy;annotations in de and en|additionally in de: Erhebungseinheit dataPackage.&shy;surveys[].&shy;population.&shy;unit (semicolon seperated)|---|mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/94d1ae4f-a441-c728-4a03-adb0eb4604af))|
|<sub>31.1.1</sub>|relation.&shy;identifier|---|if available, DOI of previous version|---|---|
|<sub>31.1.2</sub>|relation.&shy;identifierType|---|constant: DOI |---|---|
|<sub>31.1.3</sub>|relation.&shy;relationType|---|constant: IsNewVersionOf|[Appendix][] 4.1.9|---|
|<sub>32.1.2.1</sub>|publication.&shy;unstructuredPublication.&shy;freetext|dataPackage.&shy;publications[].&shy;sourceReference|---|---|---|

## Where can I find the current metadata schema of da|ra?
The metadata XML schema is best described [here](files/dara_specification.pdf). A short description of the da|ra web service API can be found [here](files/dara_API.pdf).

Further documentation like examples and controlled vocabularay is available at [da|ra](https://www.da-ra.de/downloads).

## Where can I find the specification of the additional restrictions introduced by the VerbundFDB?
The additional restrictions introduced by the VerbundFDB (aka kernset) are described [here](files/kernset_verbundfdb.pdf).

[da|ra]: https://www.da-ra.de/
[DataCite]: https://datacite.org/
[Appendix]: files/dara_specification.pdf
