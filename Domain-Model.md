<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Overview](#overview)
- [Validation](#validation)
- [DataAcquisitionProject (Post-)Validation](#dataacquisitionproject-post-validation)
	- [Project](#project)
	- [Data Package / Analysis Package](#data-package--analysis-package)
	- [Survey](#survey)
	- [DataSet](#dataset)
	- [Variable](#variable)
	- [Question](#question)
	- [Instrument](#instrument)

<!-- /TOC -->

## Overview
The following picture models the relationships and attributes of the domain objects which are managed by our system.
![Domain Model](images/domain-model.png)

## Validation
Before saving an object of the domain model it is validated by our backend. The fields of each object and their validation rules are described [here](https://dzhw.github.io/metadatamanagement/).

In addition to the validation per object there will be a [DataAcquisitionProject (Post-)Validation](#dataacquisitionproject-post-validation) which checks the consistency of the data of the entire project.

## DataAcquisitionProject (Post-)Validation
This section describes the validation rules which are applied in order to ensure consistency of the entire DataAcquisitionProject.

Post-Validation performs checks which cannot be performed during the import of a single domain object. These checks are automatically executed before a project will be released (`PostValidationService`). Some checks only run when the project is released with a version >= 1.0.0 ("full release checks"). A pre-release runs a reduced post-validation, which only checks the project requirements for data or analysis packages and whether the package exists.

Depending on the project configuration, the checks below run either for a data package project (Survey, DataSet, Variable, Question, Instrument) or for an analysis package project (Analysis Package).

The following checks are implemented.

### Project
* The project must exist.
* Only for publishers: every object type that is marked as required in the project configuration (data packages, analysis packages, surveys, data sets, instruments, questions, variables, publications, concepts) must be marked as ready by the publisher (`publisherReady`). Otherwise the error "requirements not met" is reported.

### Data Package / Analysis Package
* A data package project must contain a data package.
* An analysis package project must contain an analysis package.
* Version >= 1.0.0: an analysis package must be referenced by exactly one related publication.

### Survey
* Version >= 1.0.0: the project must contain at least one survey.

### DataSet
* dataSet.surveyIds: there must be a survey with that id
* Version >= 1.0.0: the project must contain at least one data set.

### Variable
* variable.surveyIds: there must be a survey with that id and the surveyIds must be a subset of the surveyIds of the corresponding dataSet
* variable.relatedQuestions[*].questionId: there must be a question with that id
* variable.dataSetId: there must be a data set with that id
* variable.relatedVariables: there must be a variable with that id

### Question
* question.instrumentId: there must be an instrument with that id
* question.successors: there must be a question with that id

### Instrument
* instrument.surveyIds: there must be a survey with that id
* Version >= 1.0.0: the project must contain at least one instrument.
