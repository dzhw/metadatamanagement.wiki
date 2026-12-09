<h2> Introduction </h2>

This document describes how the MDM uses the [DataCite][]<sup>1</sup> API to publish its metadata and to register a DOI (Digital Object Identifier) for each of its data package or analysis package versions. Until 2025, [da|ra][]<sup>2</sup> was used to register DOIs, which is why it is possible that da|ra is still mentioned in some parts of the documentation. Since da|ra itself registered the DOIs with DataCite, the information is to be understood synonymously.

The [VerbundFDB](https://www.forschungsdaten-bildung.de)<sup>3</sup> harvests the published metadata of data packages from da|ra in order to make it available in its [data search](https://www.forschungsdaten-bildung.de/studienliste.php?la=de). It has therefore introduced some additional restrictions to the metadata schema of da|ra. These restrictions do not apply to analysis packages. With the switch to DataCite DOI registration the published metadata is currently not harvested.

[This is an example of a registered data package at DataCite.](https://commons.datacite.org/doi.org/10.21249/dzhw:gsl2008:1.0.0)

The following questions are answered in this document:

<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [When does the MDM send metadata to DataCite? When does it register a DOI?](#when-does-the-mdm-send-metadata-to-datacite-when-does-it-register-a-doi)
- [Which metadata does the MDM send to DataCite?](#which-metadata-does-the-mdm-send-to-datacite)
- [Where can I find the current metadata schema of DataCite?](#where-can-i-find-the-current-metadata-schema-of-datacite)
- [Where can I find the specification of the additional restrictions introduced by the VerbundFDB?](#where-can-i-find-the-specification-of-the-additional-restrictions-introduced-by-the-verbundfdb)

<!-- /TOC -->

## When does the MDM send metadata to DataCite? When does it register a DOI?
The MDM sends metadata of a data package or an analysis package to [DataCite][] in case of the following events:
1. Non-beta release of a **new version** of project  (version >= 1.0.0):<br>
In this case the metadata of a data package or an anlysis package version is sent to [DataCite][] for the first time (e. g. version 1.0.0 or 2.0.0). Therefore a new DOI (`10.21249/DZHW:${projectId}:${version}`) is registered and published at [DataCite][] (`event: publish`). Only the production system uses the prefix `10.21249`; local, dev and test systems use the DataCite test prefix `10.83079` (see `DoiBuilder`). The release is triggered by clicking the release button in the [project cockpit][] of the MDM. If a previous version exists at [DataCite][], its metadata is updated as well so that both versions reference each other (`IsNewVersionOf` / `IsPreviousVersionOf`).
2. Re-release of an **existing version** of a project (version >= 1.0.0):<br>
In this case the metadata at [DataCite][] is updated (overwritten). The release is triggered by clicking the release button in the [project cockpit][] of the MDM using the same version number as before.
3. Related publications of a data package or an analysis package have changed (via import of the Citavi database):<br>
In this case the metadata at [DataCite][] is updated (overwritten) automatically.
4. Project version (aka shadow copy) has been hidden in the MDM:<br>
In this case, the data package or analysis package is updated (overwritten) at [DataCite][] meaning it is marked as "withdrawn" at [DataCite][]. The delivered metadata is still available at [DataCite][], but the version is no longer available for public users of the MDM at all.
5. Pre-release of a project (data package under embargo):<br>
In this case the metadata is registered or updated at [DataCite][] with the embargo date as `Available` date and the release date as `Accepted` date. When the project is released after the pre-release, the metadata is updated again.
6. Bulk update by an admin:<br>
Admins can update the metadata of all released projects (except beta releases 0.x.x) at once via `PUT /api/data-acquisition-projects/update-dara`.

Changes caused by related publications (event 3) are queued and sent to [DataCite][] by a scheduled job every minute (`DoiUpdateQueueService`).

## Which metadata does the MDM send to DataCite?
In each of the above cases a complete JSON document is sent to [DataCite]. Depending on the project configuration either a data package is sent to [DataCite][] or an analysis package.

### Data Package

The following table describes the mapping from the MDM domain model to [DataCite schema] (version 4.6). When Da|ra was still used to register DOIs, there were additional mandatory fields required by VerbundFDB<sup>4</sup>. Since DataCite does not maintain a full mapping for VerbundFDB, the mandatory fields are no longer relevant here. For more information on the restrictions imposed by VerbundFDB, see the following section: [Where can I find the specification of the additional restrictions introduced by the VerbundFDB?](#where-can-i-find-the-specification-of-the-additional-restrictions-introduced-by-the-verbundfdb)

| DataCite Sequence | DataCite Property | MDM property  | DataCite restrictions |
|-------------------|-------------------|--------------| ----------------------|
|1.                 | identifier    | Composition from `dataAcquisitionProject.masterId` and `dataAcquisitionProject.release.version` | 
|                   | doi / prefix / suffix | `{prefix}/DZHW:{projectId}:{version}`, prefix `10.21249` (prod) or `10.83079` (all other stages) | |
|                   | event | constant value `publish` (register and publish in one step) | |
|                   | url | `https://metadata.fdz.dzhw.eu/{release.doiPageLanguage, default en}/data-packages/{dataPackage.masterId}?version={version}` | |
|2                  | creator        | List of `dataPackage.projectContributors[]`, additionally one entry for `dataPackage.institutions` | mandatory (1-n) |
|2.1                | creators.name | `dataPackage.projectContributors[].lastName`, `dataPackage.projectContributors[].firstName`, `dataPackage.projectContributors[].middleName` | |
|2.1.a              | creators.nameType | `Personal` for persons, `Organizational` for institutions | |
|2.2                | creators.givenName | `dataPackage.projectContributors[].lastName`, `dataPackage.projectContributors[].firstName`, `dataPackage.projectContributors[].middleName` |
|2.3                | creators.familyName| `dataPackage.projectContributors[].lastName` |
|                   | creators.nameIdentifiers | List of identifiers of each creator | |
|2.4                | creators.nameIdentifiers.nameIdentifier | `dataPackage.projectContributors[].orcid` |
|2.4.a              | creators.nameIdentifiers.nameIdentifierScheme | static value `ORCID` | 
|2.4.b              | creators.nameIdentifiers.schemeUri | static value `"https://orcid.org"` |
|                   | creators.affiliation | Affiliation of each person, taken from the person's own institutions (`projectContributors[].institutions`). Only specified if the person has exactly one institution |
|2.5                | creators.affiliation.name | English name of the person's institution (`institutions[].en`) | |
|2.5.a              | creators.affiliation.affiliationIdentifier | ROR ID of the institution (`institutions[].ror`), if set | |
|2.5.b              | creators.affiliation.affiliationIdentifierScheme | constant value `ROR`, if a ROR ID is set | |
|2.5.c              | creators.affiliation.schemeUri | constant value `"https://ror.org/"`, if a ROR ID is set | |
|                   | creators (institutions) | One `Organizational` creator per entry in `dataPackage.institutions`, name = English name, German name if there is no English one. No name identifiers or affiliations | |
|                   | titles | List of `dataPackage.title[]` | mandatory (1-n) |
|3.                 | titles.title | `dataPackage.title[].de`, `dataPackage.title[].en` | |
|                   | publisher | List with constant entry for DZHW | mandatory (1) |
|4                  | publisher.name | constant value `"German Centre for Higher Education Research and Science Studies (DZHW)"` | |
|4.a                | publisher.publisherIdentifier | constant value `"https://ror.org/01n8j6z65"`| |
|4.b                | publisher.publisherIdentifierScheme | constant value `"ROR"` | |
|4.c                | publisher.schemeUri | constant value `"https://ror.org/"`| |
|5                  | publicationYear | `dataAcquisitionProject.release.firstDate`, if null: current year | mandatory (1) |
|                   | subjects | List with entries for each tag and elsst tag in all languages | |
|6.                 | subjects.subject | `dataPackage.tags[]` or `dataPackage.elsstTags[].prefLabel` |
|6.a                | subjects.subjectScheme | constant value `"CESSDA European Language Social Science Thesaurus (ELSST)"` for all ELSST tags | |
|6.b                | subjects.schemeUri | constant value `"https://thesauri.cessda.eu/elsst-7/en/"` for all ELSST tags | |
|6.c                | subjects.valueUri | `https://thesauri.cessda.eu/elsst-7/en/page/` + the tag's local name (the ELSST version is kept current by the `check-elsst-version.yml` workflow) | |
|                   | contributors | List of `dataPackage.dataCurators[]`, additionally constant entry for DZHW: name `FDZ-DZHW`, nameType `Organizational`, contributorType `Distributor`, nameIdentifier `https://ror.org/01n8j6z65` (scheme `ROR`)  | |
|7.a                | contributors.contributorType | `DataCurator` for persons, `Distributor` for DZHW entry| |
|7.1                | contributors.name | for persons `dataPackage.dataCurators[].lastName`, `dataPackage.dataCurators[].firstName`, `dataPackage.dataCurators[].middleName`  | |
|7.1.a              | contributors.nameType | `Personal` for persons, `Organizational` for institutions | |
|7.2                | contributors.givenName | `dataPackage.dataCurators[].lastName`, `dataPackage.dataCurators[].firstName`, `dataPackage.dataCurators[].middleName` | |
|7.3                | contributors.familyName| `dataPackage.dataCurators[].lastName` | |
|                   | contributors.nameIdentifiers | List of identifiers | |
|7.4                | contributors.nameIdentifiers.nameIdentifier | `dataPackage.dataCurators[].orcid` |
|7.4.a              | contributors.nameIdentifiers.nameIdentifierScheme | constant value `ORCID` |
|7.4.b              | contributors.nameIdentifiers.schemeUri | constant value `"https://orcid.org"` |
|                   | contributors.affiliation | all contributors get DZHW as their affiliation |
|7.5                | contributors.affiliation.name | constant value `German Centre for Higher Education Research and Science Studies (DZHW)` (lang `en`) | 
|7.5.a              | contributors.affiliation.affiliationIdentifier | constant value `"https://ror.org/01n8j6z65"` | |
|7.5.b              | contributors.affiliation.affiliationIdentifierScheme | constant value `ROR` | |
|7.5.c              | contributors.affiliation.schemeUri | constant value `"https://ror.org/"` |  |
|                   | dates | a list of release related dates (release date, embargo date, date of withdrawal), and field periods for all surveys | |
|8.                 | dates.date | `dataAcquisitionProject.release.firstDate`, if null: current date; for pre-released projects additionally `dataAcquisitionProject.embargoDate`; for surveys the range `survey.fieldPeriod.start/survey.fieldPeriod.end`; format: `YYYY-MM-DD` |
|8.a                | dates.dateType | `Withdrawn` for hidden projects (date: always current date), `Available` for released (date: release date) or pre-released projects (date: embargo date), `Accepted` for pre-released projects (date: release date), `Collected` for survey dates |
|8.b                | dates.dateInformation | only available for hidden projects or embargo date (explanatory text), `survey.title.en` for survey dates |
|                   | types | constant object | mandatory (1) |
|10.a               | types.resourceTypeGeneral| constant value `Dataset` | | 
|                   | alternateIdentifiers | list of alternate identifiers | | |
|11.                | alternateIdentifiers.alternateIdentifier  | constant `1` for VerbundFDB (only if `dataPackage.transmissionViaVerbundFdb` is true), constant `2` for QDN (only if a survey contains qualitative data)  | |
|11.a               | alternateIdentifiers.alternateIdentifierType | constant value `VerbundFDB` or `QDN` | | 
|                   | relatedIdentifiers | list of DOI identifiers of previous or new versions of the data package |
|12.                | relatedIdentifiers.relatedIdentifier | the DOI of the previous or new version |
|12.a               | relatedIdentifiers.relatedIdentifierType | constant value `"DOI"` |
|12.b               | relatedIdentifiers.relationType | constant value `"IsNewVersionOf"` or `"IsPreviousVersionOf"` |
|15.                | version | `dataAcquisitionProject.release.version` |
|                   | rightsList | list of rights |
|16.                | rightsList.rights | one entry per language: `"Beantragung notwendig unter {url}"` (de) and `"Application necessary under {url}"` (en) |
|                   | descriptions | list of data package and survey population descriptions | | mandatory (survey population description with `descriptionType=Methods`) |
|17.                | descriptions.description | `dataPackage.description` or `survey.population.description` |
|17.a               | descriptions.descriptionType | `Abstract` for `dataPackage.description`, `Methods` for `survey.population.description` |
|                   | geoLocations | list of survey population locations | |
|18.3               | geoLocations.geoLocationPlace | English country name of `survey.population.geographicCoverages[].country` |
|                   | fundingReferences | list of `dataPackage.sponsors` |
|19.1               | fundingReferences.funderName | `dataPackage.sponsors[].name.de` and `dataPackage.sponsors[].name.en` (one entry per language) |

### Analysis Package

The following table describes the mapping from the MDM domain model to [DataCite schema] (version 4.6).


| DataCite Sequence | DataCite Property | MDM property  | DataCite restrictions | 
|-------------------|-------------------|--------------| ----------------------|
|1.                 | Identifier    | Composition from `dataAcquisitionProject.masterId` and `dataAcquisitionProject.release.version` | | |
|                   | doi / prefix / suffix | `{prefix}/DZHW:{projectId}:{version}`, prefix `10.21249` (prod) or `10.83079` (all other stages) | |
|                   | event | constant value `publish` (register and publish in one step) | |
|                   | url | `https://metadata.fdz.dzhw.eu/{release.doiPageLanguage, default en}/analysis-packages/{analysisPackage.masterId}?version={version}` | |
|2                  | Creator        | List of `analysisPackage.authors[]`, additionally one entry for `analysisPackage.institutions` | mandatory (1-n) |
|2.1                | creators.name | `analysisPackage.authors[].lastName`, `analysisPackage.authors[].firstName`, `analysisPackage.authors[].middleName` | |
|2.1.a              | creators.nameType | `Personal` for persons, `Organizational` for institutions | | |
|2.2                | creators.givenName | `analysisPackage.authors[].lastName`, `analysisPackage.authors[].firstName`, `analysisPackage.authors[].middleName` |
|2.3                | creators.familyName| `analysisPackage.authors[].lastName` |
|                   | creators.nameIdentifiers | List of identifiers of each creator | | |
|2.4                | creators.nameIdentifiers.nameIdentifier | `analysisPackage.authors[].orcid` |
|2.4.a              | creators.nameIdentifiers.nameIdentifierScheme | static value `ORCID` |
|2.4.b              | creators.nameIdentifiers.schemeUri | static value `"https://orcid.org"` |
|                   | creators.affiliation | Affiliation of each person, taken from the person's own institutions (`authors[].institutions`). Only specified if the person has exactly one institution |
|2.5                | creators.affiliation.name | English name of the person's institution (`institutions[].en`) | |
|2.5.a              | creators.affiliation.affiliationIdentifier | ROR ID of the institution (`institutions[].ror`), if set | |
|2.5.b              | creators.affiliation.affiliationIdentifierScheme | constant value `ROR`, if a ROR ID is set | |
|2.5.c              | creators.affiliation.schemeUri | constant value `"https://ror.org/"`, if a ROR ID is set | |
|                   | creators (institutions) | One `Organizational` creator per entry in `analysisPackage.institutions`, name = English name, German name if there is no English one. No name identifiers or affiliations | |
|                   | titles | List of `analysisPackage.title[]` | mandatory (1-n) |
|3.                 | titles.title | `analysisPackage.title[].de`, `analysisPackage.title[].en` | |
|                   | publisher | List with constant entry for DZHW | mandatory (1) |
|4                  | publisher.name | constant value `"German Centre for Higher Education Research and Science Studies (DZHW)"` | |
|4.a                | publisher.publisherIdentifier | constant value `"https://ror.org/01n8j6z65"`| |
|4.b                | publisher.publisherIdentifierScheme | constant value `"ROR"` | |
|4.c                | publisher.schemeUri | constant value `"https://ror.org/"`| |
|5                  | publicationYear | `dataAcquisitionProject.release.firstDate`, if null: current year | mandatory (1) |
|                   | subjects | List with entries for each tag and elsst tag in all languages | |
|6.                 | subjects.subject | `analysisPackage.tags[]` or `analysisPackage.elsstTags[].prefLabel` |
|6.a                | subjects.subjectScheme | constant value `"CESSDA European Language Social Science Thesaurus (ELSST)"` for all ELSST tags | |
|6.b                | subjects.schemeUri | constant value `"https://thesauri.cessda.eu/elsst-7/en/"` for all ELSST tags | |
|6.c                | subjects.valueUri | `https://thesauri.cessda.eu/elsst-7/en/page/` + the tag's local name (the ELSST version is kept current by the `check-elsst-version.yml` workflow) | |
|                   | contributors | List of `analysisPackage.dataCurators[]`, additionally constant entry for DZHW: name `FDZ-DZHW`, nameType `Organizational`, contributorType `Distributor`, nameIdentifier `https://ror.org/01n8j6z65` (scheme `ROR`)  | |
|7.a                | contributors.contributorType | `DataCurator` for persons, `Distributor` for DZHW entry| |
|7.1                | contributors.name | for persons `analysisPackage.dataCurators[].lastName`, `analysisPackage.dataCurators[].firstName`, `analysisPackage.dataCurators[].middleName`  | |
|7.1.a              | contributors.nameType | `Personal` for persons, `Organizational` for institutions | | |
|7.2                | contributors.givenName | `analysisPackage.dataCurators[].lastName`, `analysisPackage.dataCurators[].firstName`, `analysisPackage.dataCurators[].middleName` |
|7.3                | contributors.familyName| `analysisPackage.dataCurators[].lastName` |
|                   | contributors.nameIdentifiers | List of identifiers | | |
|7.4                | contributors.nameIdentifiers.nameIdentifier | `analysisPackage.dataCurators[].orcid` |
|7.4.a              | contributors.nameIdentifiers.nameIdentifierScheme | constant value `ORCID` |
|7.4.b              | contributors.nameIdentifiers.schemeUri | constant value `"https://orcid.org"` |
|                   | contributors.affiliation | all contributors get DZHW as their affiliation |
|7.5                | contributors.affiliation.name | constant value `German Centre for Higher Education Research and Science Studies (DZHW)` (lang `en`) |
|7.5.a              | contributors.affiliation.affiliationIdentifier | constant value `"https://ror.org/01n8j6z65"` | |
|7.5.b              | contributors.affiliation.affiliationIdentifierScheme | constant value `ROR` | |
|7.5.c              | contributors.affiliation.schemeUri | constant value `"https://ror.org/"` |  |
|                   | dates | a list of release related dates (release date, embargo date, date of withdrawal) |
|8.                 | dates.date | `dataAcquisitionProject.release.firstDate`, if null: current date, format: `YYYY-MM-DD` |
|8.a                | dates.dateType | `Withdrawn` for hidden projects (date: always current date), `Available` for released (date: release date) or pre-released projects (date: embargo date), `Accepted` for pre-released projects (date: release date) |
|8.b                | dates.dateInformation | only available for hidden projects or embargo date |
|                   | types | constant object | mandatory (1) |
|10.a               | types.resourceTypeGeneral| constant value `Collection` |
|                   | relatedIdentifiers | list of DOI identifiers of previous or new versions of the analysis package |
|12.                | relatedIdentifiers.relatedIdentifier | the DOI of the previous or new version |
|12.a               | relatedIdentifiers.relatedIdentifierType | constant value `"DOI"` |
|12.b               | relatedIdentifiers.relationType | constant value `"IsNewVersionOf"` or `"IsPreviousVersionOf"` |
|15.                | version | `dataAcquisitionProject.release.version` |
|                   | rightsList | list of rights |
|16.                | rightsList.rights | one entry per language: `"Beantragung notwendig unter {url}"` (de) and `"Application necessary under {url}"` (en) |
|                   | descriptions | list of analysis package |
|17.                | descriptions.description | `analysisPackage.description` |
|17.a               | descriptions.descriptionType | `Abstract` for `analysisPackage.description` |
|                   | fundingReferences | list of `analysisPackage.sponsors` |
|19.1               | fundingReferences.funderName | `analysisPackage.sponsors[].name.de` and `analysisPackage.sponsors[].name.en` (one entry per language) |


## Where can I find the current metadata schema of DataCite?
The metadata JSON schema is best described [here](https://datacite-metadata-schema.readthedocs.io/en/4.6/properties/).
It also includes examples and controlled vocabulary.

The documentation of the DataCite API can be found [here](https://support.datacite.org/reference/get_dois).

## Where can I find the specification of the additional restrictions introduced by the VerbundFDB?
The additional restrictions introduced by the VerbundFDB (aka Kernset) are described [here](https://www.pedocs.de/volltexte/2022/22321/pdf/fdb-info_7_Harzenetter_ua_Kernset_und_dara-Harvesting_im_VerbundFDB_2019_v1.0.pdf_A.pdf).


[da|ra]: https://www.da-ra.de/
[DataCite]: https://datacite.org/
[project cockpit]: https://metadatamanagement.readthedocs.io/de/latest/03_ProjektCockpit.html
[DataCite schema]: https://datacite-metadata-schema.readthedocs.io/en/4.6/properties/

*****
<sup>1</sup> DataCite is an international consortium assigning persistent identifiers to data sets. It organizes the administration of DOI prefixes and the connection to the International DOI Foundation (IDF).  
<sup>2</sup> da|ra is a DOI registration agency for social and economic data in Germany. It is connected to [DataCite][] which organizes the administration of prefixes and the connection to the International DOI Foundation (IDF).  
<sup>3</sup> The VerbundFDB is a research data infrastructure for empirical educational research collecting and sharing research data and information. The FDZ-DZHW is a network partner within the VerbundFDB.  
<sup>4</sup> If both da|ra restrictions and VerbundFDB restrictions have "---", this means we send these attributes voluntarily and/or the attributes are marked "optional" by the VerbundFDB Kernset

