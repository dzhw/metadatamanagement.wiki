# Domain Model
<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Overview](#overview)
- [Validation](#validation)
	- [DataAcquisitionProject](#dataacquisitionproject)
		- [Release](#release)
	- [Survey](#survey)
	- [DataSet](#dataset)
		- [SubDataSet](#subdataset)
	- [Variable](#variable)
		- [FilterDetails](#filterdetails)
		- [GenerationDetails](#generationdetails)
		- [Distribution](#distribution)
			- [Statistics](#statistics)
			- [Histogram](#histogram)
			- [Missing](#missing)
			- [ValidResponse](#validresponse)
		- [Questionnaire](#questionnaire)
 - [Citation](#citation)
 - [RelatedPublication](#relatedPublication)
- [DataAcquisitionProject (Post-)Validation](#dataacquisitionproject-post-validation)

<!-- /TOC -->

## Overview
The following picture models the relationships and attributes of the domain objects which are managed by our system.
![Domain Model](images/domain-model.png)

## Validation
Before saving an object of the domain model it is validated by our backend. This section describes the validation rules for each attribute of each object.

In addition to the validation per object there will be a [DataAcquisitionProject (Post-)Validation](#dataacquisitionproject-post-validation) which checks the consistency of the data of the entire project.

For Strings and I18nStrings the following abbreviations restrict the max length (number of characters):
- **SMALL**: 32 characters
- **MEDIUM**: 128 characters
- **LARGE**: 2048 characters (2KB)
- **X-LARGE**: 1 MB

### DataAcquisitionProject
| Attribute |      Validation Rules      |
|------------|:---------------------------|
| id         | Mandatory, Max Length SMALL, Alphanumeric (with German Umlauts and ß)                           |

### Study
| Attribute |      Validation Rules      |
|------------|:---------------------------|
| id | Mandatory, Max Length MEDIUM, Alphanumeric (with German Umlauts and ß) + "-", Pattern (DataAcquisitionProjectId + "-" + title.en) |
| title | Mandatory, Max Length MEDIUM |
| description | Mandatory, Max Length LARGE|
| institution| Mandatory, Max Length SMALL|
| surveySeries | Max Length MEDIUM |
| sponsor| Max Length MEDIUM |
| citationHint | Max Length MEDIUM |
| authors | Max Length MEDIUM |
| accessWays| Mandatory, Must only contain "cuf", "suf" and "remote" |

#### Release
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| version    | Mandatory, Max Length SMALL, Numeric + "." |
| doi | Max Length MEDIUM |
| date | Mandatory |
| notes | Max Length LARGE |

### Survey
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| id         | Mandatory, Max Length MEDIUM, Alphanumeric (with German Umlauts and ß) + "-", Pattern (DataAcquisitionProjectId + "-" + "sy" + Number)                          |
| title | Max Length MEDIUM |
| fieldPeriod | Mandatory, start before end, Date Format is yyyy-MM-dd (e.g. 2011-12-23)|
| population | Mandatory, Max Length LARGE |
| sample | Mandatory, Max Length LARGE |
| surveyMethod | Mandatory, Max Length MEDIUM |
| dataSetIds | Mandatory, Min Size 1  |
| instrumentIds | Mandatory, Min Size 1  |

### DataSet
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| id         | Mandatory, Max Length MEDIUM, Alphanumeric (with German Umlauts and ß) + "-", Pattern (DataAcquisitionProjectId + "-" + "ds" + Number)                          |
| description | Max Length LARGE |
| variableIds | Mandatory, Min Size 1  |
| surveyIds | Mandatory, Min Size 1  |
| subDataSets | Mandatory, Min Size 1  |
| type | Mandatory,  de = "Personendaten", "Episodendaten", en = "???", "???"|

### SubDataSet
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| name | Mandatory, Max Length SMALL |
| description | Mandatory, Max Length MEDIUM |
| accessWays | Mandatory, Must only contain "cuf", "suf" and "remote" |

### Variable
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| id         | Mandatory, Max Length MEDIUM, Alphanumeric (with German Umlauts and ß) + "-" + "_", Pattern (DataAcquisitionProjectId + "-" + variable name)  |
| dataType | Mandatory, de = "string", "datum" or "numerisch", en = "string", "date" or "numeric" |
| scaleLevel | Mandatory if dataType is numeric, de = "nominal" or "ordinal" or "kontinuierlich", en = "nominal" or "ordinal" or "continous" |
| name | Mandatory, Max Length SMALL, Unique within DataAcquisitionProject, Alphanumeric (english) + "_" and must not start with a number |
| description | Max Length LARGE |
| label | Max Length Medium, either de or en must be present |
| accessWays | Mandatory, Min Size 1, Must only contain "cuf", "suf" and "remote" |
| surveyIds | Mandatory, Min Size 1  |
| dataSetIds | Mandatory, Min Size 1  |
| atomicQuestionText | Max Length LARGE |

#### FilterDetails
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| expression | Mandatory, Max Length MEDIUM |
| description | Max Length LARGE |
| expressionLanguage | Mandatory, either "Stata" or "SpEL" |

#### GenerationDetails
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| description | Max Length X-LARGE |
| rule | Mandatory, if there is a ruleExpressionLanguage, max Length LARGE, either rule or description(.de or .en) must be set or all can be set |
| ruleExpressionLanguage | Mandatory, if there is a rule, either "Stata" or "R" |

#### Distribution
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| totalAbsoluteFrequency | Mandatory |
| totalValidAbsoluteFrequency | Mandatory |
| totalValidRelativeFrequency | Mandatory |

##### Statistics
No validation rules are applied apart from the fact that each attribute must be a number.

##### Histogram
No validation rules are applied apart from the fact that each attribute must be a number.

##### Missing
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| code | Mandatory, Unique within one variable |
| label | Max Length MEDIUM |
| absoluteFrequency | Mandatory |
| relativeFrequency | Mandatory |
| validRelativeFrequency | Mandatory |

##### ValidResponse
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| label | Max Length LARGE |
| absoluteFrequency | Mandatory |
| relativeFrequency | Mandatory |
| validRelativeFrequency | Mandatory |
| value | Mandatory, Max Length SMALL, has to be numeric, if variable.dataType=numeric, has to be an [ISO 8601 Date](https://de.wikipedia.org/wiki/ISO_8601) (More Information at [LocalDateTime Java Api](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDateTime.html) ), if variable.dataType=date |

### Question
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| id         | Mandatory, Max Length MEDIUM, Alphanumeric (with German Umlauts and ß) + "-", Pattern (instrumentId + "-" + number) The number can contain dots                         |
| number | Mandatory, Max Length SMALL |
| questionText | Mandatory, Max Length LARGE |
| instruction | Max Length LARGE |
| introduction | Max Length LARGE |
| type | Mandatory,  de = "Single Choice" or "Offen" or "Mehrfachnennung" or "Itembatterie" or "Matrix", en = "Single Choice" or "Open" or "Multiple Choice" or "Item Set" or "Grid" |
| additionalQuestionText | Max Length X-LARGE |
| imageType | Mandatory, must be "png"  |
| technicalRepresentation | Max Length X-LARGE |
| instrumentId | Mandatory |
| surveyId | Mandatory |

### Instrument
coming soon

### Citation
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| id         | Mandatory, Max Length MEDIUM, no whitespace |
| author     | Max Length MEDIUM |
| bookTitle     | Max Length LARGE |
| chapter     | Max Length MEDIUM|
| edition     | Max Length MEDIUM |
| editor     | Max Length MEDIUM |
| institution     | Max Length MEDIUM |
| journal     | Max Length MEDIUM |
| title     | Max Length LARGE |
| series     | Max Length LARGE |
| volume     | Max Length SMALL |
| type     | Max Length MEDIUM |
| pages     | Max Length SMALL |
| publisher     | Max Length MEDIUM |
| organization     | Max Length MEDIUM |
| number     | Max Length SMALL|
| school     | Max Length MEDIUM |
| note     | Max Length LARGE |
| howPublished     | Max Length MEDIUM |
| citationString | Mandatory, Max Length MEDIUM |
| sourceReference | Mandatory, Max Length LARGE |

### RelatedPublication
| Attribute |      Validation Rules      |
|------------|:--------------------------|
| id         | Mandatory, Max Length MEDIUM, no whitespace |
| sourceReference | Mandatory, Max Length LARGE |
| abstract | Max Length X-LARGE |
| doi | Max Length MEDIUM |
| sourceLink | valid url ([regex of URL](https://mathiasbynens.be/demo/url-regex)(@diegoperini)) |
| title | Mandatory, Max Length MEDIUM |


## DataAcquisitionProject (Post-)Validation
This section describes the validation rules which are applied in order to ensure consistency of the entire DataAcquisitionProject.

Post-Validation performs checks which cannot be performed during the import of a single domain object.

The following checks are implemented.

### Survey
* survey.VariableIds: there must be a variable with that id
* survey.QuestionnaireId: there must be a questionaire with that id
* survey.DataSetIds: there must be a dataset with that id
* survey.InstrumentIds: there must be an instrument with that id

### DataSet
* dataSet.SurveyIds: there must be a survey with that id
* dataSet.VariableIds: there must be a variable with that id

### Variable
* variable.SurveyId: there must be a survey with that id
* variable.DataSetIds: there must be a dataset with that id
* variable.SameVariablesInPanel: there must be a variable with that id
* variable.atomicQuestionId: there must be a AQ with that id

### Question
* question.VariableIds: there must be a variable with that id
* question.InstrumentId: there must be an instrument with that id
* question.SurveyId: there must be a survey with that id

### Study
* study.SurveyId: there must be a survey with that id
* study.DataSetIds: there must be a dataset with that id
* study.InstrumentId: there must be an instrument with that id
* study.RelatedPublicationId: there must be a related publication with that id

### Citation
Coming soon
### RelatedPublication
Coming soon