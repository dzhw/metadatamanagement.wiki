<h2> Introduction </h2>

This document describes how the MDM uses the [da|ra][]<sup>1</sup> API to publish its metadata and to register a DOI (Digital Object Identifier) for each of its data package or analysis package versions.

The [VerbundFDB](https://www.forschungsdaten-bildung.de)<sup>2</sup> harvests the published metadata of data packages from da|ra in order to make it available in its [data search](https://www.forschungsdaten-bildung.de/studienliste.php?la=de). It has therefore introduced some additional restrictions to the metadata schema of da|ra. These restrictions do not apply to analysis packages.

[This is an example of a registered data package at da|ra.](https://www.da-ra.de/dara/search/search_show?v=1&res_id=652684&lang=en&mdlang=en&detail=true&q=defaultSearch%3A%28dzhw%29&rtList=&personal=false&widget=&widgetclient=&offset=0&max=10)

The following questions are answered in this document:

<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [When does the MDM send metadata to da|ra? When does it register a DOI?](#when-does-the-mdm-send-metadata-to-dara-when-does-it-register-a-doi)
- [Which metadata does the MDM send to da|ra?](#which-metadata-does-the-mdm-send-to-dara)
- [Where can I find the current metadata schema of da|ra?](#where-can-i-find-the-current-metadata-schema-of-dara)
- [Where can I find the specification of the additional restrictions introduced by the VerbundFDB?](#where-can-i-find-the-specification-of-the-additional-restrictions-introduced-by-the-verbundfdb)
- [What happens to the registered data package information at da|ra?](#what-happens-to-the-registered-data-package-information-at-dara)

<!-- /TOC -->

## When does the MDM send metadata to da|ra? When does it register a DOI?
The MDM sends metadata of a data package or an analysis package to [da|ra][] in case of the following events:
1. Non-beta release of a **new version** of project  (version >= 1.0.0):<br>
In this case the metadata of a data package or an anlysis package version is sent to [da|ra][] for the first time (e. g. version 1.0.0 or 2.0.0). Therefore a new DOI (`10.21249/DZHW:${projectId}:${version}`) is registered at [DataCite][] by [da|ra][]. The release is triggered by clicking the release button in the [project cockpit][] of the MDM.
2. Re-release of an **existing version** of a project (version >= 1.0.0):<br>
In this case the metadata at [da|ra][] is updated (overwritten). The release is triggered by clicking the release button in the [project cockpit][] of the MDM using the same version number as before.
3. Related publications of a data package or an analysis package have changed (via import of the Citavi database):<br>
In this case the metadata at [da|ra][] is updated (overwritten) automatically.
4. Project version (aka shadow copy) has been hidden in the MDM:<br>
In this case, the data package or analysis package is updated (overwritten) at da|ra meaning it is marked as "not available" at da|ra. The delivered metadata is still available at da|ra, but the version is no longer available for public users of the MDM at all.

## Which metadata does the MDM send to da|ra?
In each of the above cases a complete XML document is sent to [da|ra][]. Depending on the project configuration either a data package is sent to da|ra or an analysis package.

### Data Package

The current template for the XML document for data packages can be found [here](https://github.com/dzhw/metadatamanagement/blob/development/src/main/resources/templates/dara/register_data_package.xml.tmpl).

The following table describes the mapping from the MDM domain model to da|ra's XML schema. It also shows which XML elements have further restrictions introduced by the VerbundFDB.<sup>3</sup>

|<sub>da\|ra sequence</sub>|<sub>da\|ra property</sub>|<sub>MDM property</sub>|<sub>MDM computed from ... </sub>|<sub>da\|ra restrictions (controlled vocabulary)</sub>|<sub>VerbundFDB restrictions (controlled vocabulary)</sub>|
|:---|:---|:---|:---|:---|:---|
|<sub>1</sub>|<sub>resouceType</sub>|<sub>---</sub>|<sub>constant: Dataset</sub>|<sub>mandatory ([Appendix][] 4.1.1)</sub>|<sub>mandatory</sub>|
|<sub>2.1</sub>|<sub>resouceTypeFree.&shy;typeName</sub>|<sub>---</sub>|<sub>dataPackage.&shy;surveys[].&shy;dataType in en and de</sub>|<sub>---</sub>|<sub>mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/5c4748e0-bcaa-c3c3-e5af-dd481fddbf0c))</sub>|
|<sub>3.1</sub>|<sub>resourceIdentifier</sub>|<sub>---</sub>|<sub>dzhw:${dataAcquisitionProject.&shy;masterId}:1.0.0</sub>|<sub>mandatory (since we might want to update metadata)</sub>|<sub>---</sub>|
|<sub>3.2</sub>|<sub>currentVersion</sub>|<sub>dataAcquisitionProject.&shy;release.&shy;version</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>4.1.2</sub>|<sub>title.&shy;titleName</sub>|<sub>dataPackage.&shy;title in en and de</sub>|<sub>---</sub>|<sub>mandatory</sub>|<sub>mandatory</sub>|
|<sub>7.1.1.1</sub>|<sub>creator.&shy;person.&shy;firstName</sub>|<sub>dataPackage.&shy;projectContributors[].&shy;firstName</sub>|<sub>---</sub>|<sub>mandatory</sub>|<sub>mandatory</sub>|
|<sub>7.1.1.2</sub>|<sub>creator.&shy;person.&shy;middleName</sub>|<sub>dataPackage.&shy;projectContributors[].&shy;middleName</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>7.1.1.3</sub>|<sub>creator.&shy;person.&shy;lastName</sub>|<sub>dataPackage.&shy;projectContributors[].&shy;lastName</sub>|<sub>---</sub>|<sub>mandatory</sub>|<sub>mandatory</sub>|
|<sub>7.1.1.4.1.1</sub>|<sub>creator.&shy;person.&shy;personIDs.&shy;personID.&shy;identifierURI</sub>|<sub>dataPackage.&shy;projectContributors[].&shy;orcid</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>7.1.1.4.1.2</sub>|<sub>creator.&shy;person.&shy;personIDs.&shy;personID.&shy;identifierSchema</sub>|<sub>---</sub>|<sub>constant: ORCID</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>7.1.2.1</sub>|<sub>creator.&shy;institution.&shy;institutionName</sub>|<sub>dataPackage.&shy;institutions[] in de if available else en</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>8.1</sub>|<sub>dataUrl</sub>|<sub>---</sub>|<sub>Prod URL of data package version</sub>|<sub>mandatory</sub>|<sub>mandatory</sub>|
|<sub>9</sub>|<sub>doiProposal</sub>|<sub>---</sub>|<sub>DZHW:${dataAcquisitionProject.&shy;masterId}:${dataAcquisitionProject.&shy;release.&shy;version}</sub>|<sub>mandatory (since we might want to register a new DOI)</sub>|<sub>mandatory</sub>|
|<sub>10.1</sub>|<sub>publicationDate.&shy;date</sub>|<sub>dataAcquisitionProject.&shy;release.&shy;firstDate</sub>|<sub>---</sub>|<sub>mandatory</sub>|<sub>mandatory</sub>|
|<sub>13.1</sub>|<sub>availability.&shy;availabilityType</sub>|<sub>---</sub>|<sub>constant: Delivery<br> if dataPackage is hidden: NotAvailable</sub>|<sub>mandatory ([Appendix][] 4.1.3)</sub>|<sub>mandatory</sub>|
|<sub>13.2</sub>|<sub>availability.&shy;availabilityFree</sub>|<sub>---</sub>|<sub>constant: "Beantragung notwendig unter..."/"Application necessary under ..." in de and en</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>16.1.1</sub>|<sub>alternativeID.&shy;identifier</sub>|<sub>---</sub>|<sub>constant: 1</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>16.1.2</sub>|<sub>alternativeID.&shy;type</sub>|<sub>---</sub>|<sub>constant: VerbundFDB</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>16.1.1</sub>|<sub>alternativeID.&shy;identifier</sub>|<sub>---</sub>|<sub>constant: 2</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>16.1.2</sub>|<sub>alternativeID.&shy;type</sub>|<sub>---</sub>|<sub>constant: QDN</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>19</sub>|<sub>freeKeywords</sub>|<sub>---</sub>|<sub>dataPackage.&shy;tags in de and en</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>20.1.2</sub>|<sub>description.&shy;freetext</sub>|<sub>dataPackage.&shy;description in de and en</sub>|<sub>---</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>20.1.3</sub>|<sub>description.&shy;type</sub>|<sub>---</sub>|<sub>constant: Abstract</sub>|<sub>[Appendix][] 4.1.4</sub>|<sub>mandatory (constant: Abstract)</sub>|
|<sub>21.1.1</sub>|<sub>geographicCoverage.&shy;geographicCoverageControlled</sub>|<sub>---</sub>|<sub>deduplicated(dataPackage.&shy;surveys[].&shy;population.&shy;geographicCoverages[]).&shy;country</sub>|<sub>---</sub>|<sub>mandatory if 21.1.2.1 empty (country code)</sub>|
|<sub>21.1.2.1</sub>|<sub>geographicCoverage.&shy;geographicCoveragesFree.&shy;geographicCoverageFree.&shy;freeText</sub>|<sub>---</sub>|<sub>deduplicated(dataPackage.&shy;surveys[].&shy;population.&shy;geographicCoverages[]).&shy;description in de and en</sub>|<sub>---</sub>|<sub>mandatory if 21.1.1 empty</sub>|
|<sub>22.1.2</sub>|<sub>universe.&shy;sampled</sub>|<sub>---</sub>|<sub>html list of dataPackage.&shy;surveys[].&shy;population.&shy;description in de and en, survey.&shy;title is used as title of each list item</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>23.1.2</sub>|<sub>sampling.&shy;method</sub>|<sub>---</sub>|<sub>semicolon seperated list of dataPackage.&shy;surveys[].&shy;sample in de and en</sub>|<sub>---</sub>|<sub>mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/1d791cc7-6d8d-dd35-b1ef-0eec9c31bbb5))</sub>|
|<sub>24.1.1.1</sub>|<sub>temporalCoverage.&shy;temporalCoverageFormal.&shy;startDate</sub>|<sub>dataPackage.&shy;surveys[].&shy;fieldPeriod.&shy;start</sub>|<sub>---</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>24.1.1.2</sub>|<sub>temporalCoverage.&shy;temporalCoverageFormal.&shy;enDate</sub>|<sub>dataPackage.&shy;surveys[].&shy;fieldPeriod.&shy;end</sub>|<sub>---</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>24.1.2.1.2</sub>|<sub>temporalCoverage.&shy;temporalCoverageFree.&shy;freetext</sub>|<sub>dataPackage.&shy;surveys[].&shy;title in de and en</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>25.1.1</sub>|<sub>timeDimension.&shy;timeDimensionType</sub>|<sub>---</sub>|<sub>dataPackage.&shy;surveyDesign (mapped to "CrossSection" or "Longitudinal.Panel")</sub>|<sub>[Appendix][] 4.1.5</sub>|<sub>mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/56cc4164-6731-7d54-c97f-ad9bd24bf1b7))</sub>|
|<sub>26.1.1.1</sub>|<sub>contributor.&shy;person.&shy;firstName</sub>|<sub>dataPackage.&shy;dataCurators[].&shy;firstName</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.1.2</sub>|<sub>contributor.&shy;person.&shy;firstName</sub>|<sub>dataPackage.&shy;dataCurators[].&shy;middleName</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.1.3</sub>|<sub>contributor.&shy;person.&shy;firstName</sub>|<sub>dataPackage.&shy;dataCurators[].&shy;lastName</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.1.4</sub>|<sub>contributor.&shy;person.&shy;contributorType</sub>|<sub>---</sub>|<sub>constant: DataCurator</sub>|<sub>[Appendix][] 4.1.6</sub>|<sub>---</sub>|
|<sub>26.1.1.5.1.1</sub>|<sub>contributor.&shy;person.&shy;personIDs.&shy;personID.&shy;identifierURI</sub>|<sub>dataPackage.&shy;dataCurators[].&shy;orcid</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.1.5.1.2</sub>|<sub>contributor.&shy;person.&shy;personIDs.&shy;personID.&shy;identifierSchema</sub>|<sub>---</sub>|<sub>constant: ORCID</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.2.1</sub>|<sub>contributor.&shy;institution.&shy;institutionName</sub>|<sub>---</sub>|<sub>constant: FDZ-DZHW</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>26.1.2.2</sub>|<sub>contributor.&shy;institution.&shy;contributorType</sub>|<sub>---</sub>|<sub>constant: Distributor</sub>|<sub>[Appendix][] 4.1.6</sub>|<sub>mandatory (Distributor)</sub>|
|<sub>27.1.2.1</sub>|<sub>fundingReference.&shy;institution.&shy;institutionName</sub>|<sub>dataPackage.&shy;sponsors[] in de if available else en</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>28.1.1</sub>|<sub>collectionMode.&shy;collectionModeType</sub>|<sub>---</sub>|<sub>one entry per dataPackage.&shy;surveys[].&shy;instruments[].&shy;type mapped to cv</sub>|<sub> [Appendix][] 4.1.7 </sub>|<sub> mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/a1fb802d-6075-d123-1f26-6eb9f20d9984))</sub>|
|<sub>28.1.2.1.2</sub>|<sub>collectionMode.&shy;collectionModeFree.&shy;freetext</sub>|<sub>---</sub>|<sub>dataPackage.&shy;surveys[].&shy;title: dataPackage.&shy;surveys[].&shy;surveyMethod in de and en</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>29.1.2</sub>|<sub>dataSet.&shy;unitType</sub>|<sub>---</sub>|<sub>constant: Individual </sub>|<sub>[Appendix][] 4.1.8</sub>|<sub>---</sub>|
|<sub>29.1.3</sub>|<sub>dataSet.&shy;numberUnits</sub>|<sub>dataPackage.&shy;dataSets[].&shy;subDataSets[].&shy;numberOfObservations</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>29.1.4</sub>|<sub>dataSet.&shy;numberVariables</sub>|<sub>---</sub>|<sub>dataPackage.&shy;dataSets[].&shy;variables[].&shy;length</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>29.1.6.1.1</sub>|<sub>dataSet.&shy;files.&shy;file.&shy;name</sub>|<sub>dataPackage.&shy;dataSets[].&shy;subDataSets[].&shy;name</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>30.1.2</sub>|<sub>note.&shy;text</sub>|<sub>dataPackage.&shy;annotations in de and en</sub>|<sub>additionally in de: Erhebungseinheit dataPackage.&shy;surveys[].&shy;population.&shy;unit (semicolon seperated)</sub>|<sub>---</sub>|<sub>mandatory ([cv](https://mdr.iqb.hu-berlin.de/#/catalog/94d1ae4f-a441-c728-4a03-adb0eb4604af))</sub>|
|<sub>31.1.1</sub>|<sub>relation.&shy;identifier</sub>|<sub>---</sub>|<sub>if available, DOI of previous version</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>31.1.2</sub>|<sub>relation.&shy;identifierType</sub>|<sub>---</sub>|<sub>constant: DOI </sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>31.1.3</sub>|<sub>relation.&shy;relationType</sub>|<sub>---</sub>|<sub>constant: IsNewVersionOf</sub>|<sub>[Appendix][] 4.1.9</sub>|<sub>---</sub>|
|<sub>32.1.2.1</sub>|<sub>publication.&shy;unstructuredPublication.&shy;freetext</sub>|<sub>dataPackage.&shy;publications[].&shy;sourceReference</sub>|<sub>---</sub>|<sub>---</sub>|<sub>---</sub>|

### Analysis Package

The current template for the XML document for analysis packages can be found [here](https://github.com/dzhw/metadatamanagement/blob/development/src/main/resources/templates/dara/register_analysis_package.xml.tmpl).

The following table describes the mapping from the MDM domain model to da|ra's XML schema.

|<sub>da\|ra sequence</sub>|<sub>da\|ra property</sub>|<sub>MDM property</sub>|<sub>MDM computed from ... </sub>|<sub>da\|ra restrictions (controlled vocabulary)</sub>|
|:---|:---|:---|:---|:---|
|<sub>1</sub>|<sub>resouceType</sub>|<sub>---</sub>|<sub>constant: Collection</sub>|<sub>mandatory ([Appendix][] 4.1.1)</sub>|
|<sub>3.1</sub>|<sub>resourceIdentifier</sub>|<sub>---</sub>|<sub>dzhw:${dataAcquisitionProject.&shy;masterId}:1.0.0</sub>|<sub>mandatory (since we might want to update metadata)</sub>|
|<sub>3.2</sub>|<sub>currentVersion</sub>|<sub>dataAcquisitionProject.&shy;release.&shy;version</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>4.1.2</sub>|<sub>title.&shy;titleName</sub>|<sub>analysisPackage.&shy;title in en and de</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>7.1.1.1</sub>|<sub>creator.&shy;person.&shy;firstName</sub>|<sub>analysisPackage.&shy;authors[].&shy;firstName</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>7.1.1.2</sub>|<sub>creator.&shy;person.&shy;middleName</sub>|<sub>analysisPackage.&shy;authors[].&shy;middleName</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>7.1.1.3</sub>|<sub>creator.&shy;person.&shy;lastName</sub>|<sub>analysisPackage.&shy;authors[].&shy;lastName</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>7.1.1.4.1.1</sub>|<sub>creator.&shy;person.&shy;personIDs.&shy;personID.&shy;identifierURI</sub>|<sub>analysisPackage.&shy;authors[].&shy;orcid</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>7.1.1.4.1.2</sub>|<sub>creator.&shy;person.&shy;personIDs.&shy;personID.&shy;identifierSchema</sub>|<sub>---</sub>|<sub>constant: ORCID</sub>|<sub>---</sub>|
|<sub>7.1.2.1</sub>|<sub>creator.&shy;institution.&shy;institutionName</sub>|<sub>analysisPackage.&shy;institutions[] in de if available else en</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>8.1</sub>|<sub>dataUrl</sub>|<sub>---</sub>|<sub>Prod URL of analysis package version</sub>|<sub>mandatory</sub>|
|<sub>9</sub>|<sub>doiProposal</sub>|<sub>---</sub>|<sub>DZHW:${dataAcquisitionProject.&shy;masterId}:${dataAcquisitionProject.&shy;release.&shy;version}</sub>|<sub>mandatory (since we might want to register a new DOI)</sub>|
|<sub>10.1</sub>|<sub>publicationDate.&shy;date</sub>|<sub>dataAcquisitionProject.&shy;release.&shy;firstDate</sub>|<sub>---</sub>|<sub>mandatory</sub>|
|<sub>13.1</sub>|<sub>availability.&shy;availabilityType</sub>|<sub>---</sub>|<sub>constant: Delivery<br> if analysisPackage is hidden: NotAvailable</sub>|<sub>mandatory ([Appendix][] 4.1.3)</sub>|
|<sub>13.2</sub>|<sub>availability.&shy;availabilityFree</sub>|<sub>---</sub>|<sub>constant: "Download oder Beantragung notwendig unter..."/"Download or application necessary under ..." in de and en</sub>|<sub>---</sub>|
|<sub>19</sub>|<sub>freeKeywords</sub>|<sub>---</sub>|<sub>analysisPackage.&shy;tags in de and en</sub>|<sub>---</sub>|
|<sub>20.1.2</sub>|<sub>description.&shy;freetext</sub>|<sub>analysisPackage.&shy;description in de and en</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>20.1.3</sub>|<sub>description.&shy;type</sub>|<sub>---</sub>|<sub>constant: Abstract</sub>|<sub>[Appendix][] 4.1.4</sub>|
|<sub>26.1.1.1</sub>|<sub>contributor.&shy;person.&shy;firstName</sub>|<sub>analysisPackage.&shy;dataCurators[].&shy;firstName</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.1.2</sub>|<sub>contributor.&shy;person.&shy;firstName</sub>|<sub>analysisPackage.&shy;dataCurators[].&shy;middleName</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.1.3</sub>|<sub>contributor.&shy;person.&shy;firstName</sub>|<sub>analysisPackage.&shy;dataCurators[].&shy;lastName</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.1.4</sub>|<sub>contributor.&shy;person.&shy;contributorType</sub>|<sub>---</sub>|<sub>constant: DataCurator</sub>|<sub>[Appendix][] 4.1.6</sub>|
|<sub>26.1.1.5.1.1</sub>|<sub>contributor.&shy;person.&shy;personIDs.&shy;personID.&shy;identifierURI</sub>|<sub>analysisPackage.&shy;dataCurators[].&shy;orcid</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>26.1.1.5.1.2</sub>|<sub>contributor.&shy;person.&shy;personIDs.&shy;personID.&shy;identifierSchema</sub>|<sub>---</sub>|<sub>constant: ORCID</sub>|<sub>---</sub>|
|<sub>26.1.2.1</sub>|<sub>contributor.&shy;institution.&shy;institutionName</sub>|<sub>---</sub>|<sub>constant: FDZ-DZHW</sub>|<sub>---</sub>|
|<sub>26.1.2.2</sub>|<sub>contributor.&shy;institution.&shy;contributorType</sub>|<sub>---</sub>|<sub>constant: Distributor</sub>|<sub>[Appendix][] 4.1.6</sub>|
|<sub>27.1.2.1</sub>|<sub>fundingReference.&shy;institution.&shy;institutionName</sub>|<sub>analysisPackage.&shy;sponsors[] in de if available else en</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>30.1.2</sub>|<sub>note.&shy;text</sub>|<sub>analysisPackage.&shy;annotations in de and en</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>31.1.1</sub>|<sub>relation.&shy;identifier</sub>|<sub>---</sub>|<sub>if available, DOI of previous version</sub>|<sub>---</sub>|<sub>---</sub>|
|<sub>31.1.2</sub>|<sub>relation.&shy;identifierType</sub>|<sub>---</sub>|<sub>constant: DOI </sub>|<sub>---</sub>|
|<sub>31.1.3</sub>|<sub>relation.&shy;relationType</sub>|<sub>---</sub>|<sub>constant: IsNewVersionOf</sub>|<sub>[Appendix][] 4.1.9</sub>|
|<sub>32.1.2.1</sub>|<sub>publication.&shy;unstructuredPublication.&shy;freetext</sub>|<sub>analysisPackage.&shy;publications[].&shy;sourceReference</sub>|<sub>---</sub>|<sub>---</sub>|

## Where can I find the current metadata schema of da|ra?
The metadata XML schema is best described [here](files/dara_specification.pdf). A short description of the da|ra web service API can be found [here](files/dara_API.pdf).

Further documentation like examples and controlled vocabulary is available at [da|ra](https://www.da-ra.de/downloads).

## Where can I find the specification of the additional restrictions introduced by the VerbundFDB?
The additional restrictions introduced by the VerbundFDB (aka Kernset) are described [here](files/kernset_verbundfdb.pdf).


## What happens to the registered data package information at da|ra?
see https://github.com/dzhw/FDZ_Allgemein/wiki/Strukturierte-Metadaten#schnittstellen-und-standards-zu-unseren-metadaten

[da|ra]: https://www.da-ra.de/
[DataCite]: https://datacite.org/
[Appendix]: files/dara_specification.pdf
[project cockpit]: https://metadatamanagement.readthedocs.io/de/latest/03_ProjektCockpit.html

*****
<sup>1</sup> da|ra is a DOI registration agency for social and economic data in Germany. It is connected to [DataCite][] which organizes the administration of prefixes and the connection to the International DOI Foundation (IDF).  
<sup>2</sup> The VerbundFDB is a research data infrastructure for empirical educational research collecting and sharing research data and information. The FDZ-DZHW is a network partner within the VerbundFDB.  
<sup>3</sup> If both da|ra restrictions and VerbundFDB restrictions have "---", this means we send these attributes voluntarily and/or the attributes are marked "optional" by the VerbundFDB Kernset
