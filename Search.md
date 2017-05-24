This document describes which fields are indexed for our full text search. This means that the strings the user types into our search box are matched against the content of these fields.

For each domain object all fields are indexed. In addition to the domain object itself the fields of related domain objects are indexed as sub documents.

The following list describes all fields of the sub documents. The complete search documents follow after this list:
- Study Sub Document:
  - id
  - title
  - institution
  - surveySeries
  - sponsor
  - authors
  - description
  - annotations
- Data Set Sub Document:
  - id
  - number
  - format
  - description
  - annotations
- Variable Sub Document:
  - id
  - name
  - label
  - annotations
- Instrument Sub Document:
  - id
  - title
  - number
  - description
  - annotations
- Question Sub Document:
  - id
  - number
  - questionText
  - topic
  - annotations
- Survey Sub Document:
  - id
  - title
  - population
  - number
  - surveyMethod
  - annotations
- Related Publication Sub Document:
  - id
  - doi
  - title
  - authors

## Study Search Document
All fields of the domain object Study are available in the search index. Additionally the following sub documents are available:
- List of Data-Set-Sub-Documents of all data Sets available in this study
- List of Variable-Sub-Documents of all variables available in this study
- List of Related-Publication-Sub-Documents of all publications using this study
- List of Survey-Sub-Documents of all surveys available in this study
- List of Question-Sub-Documents of all questions available in this study
- List of Instrument-Sub-Documents of all instruments available in this study

## Data Set Search Document
All fields of the domain object DataSet are available in the search index. Additionally the following sub documents are available:
- Study-Sub-Document of the study containing this data set
- List of Variable-Sub-Documents of all variables available in this data set
- List of Related-Publication-Sub-Documents of all publications using this data set
- List of Survey-Sub-Documents of all surveys using this data set

## Variable Search Document
All fields of the domain object Variable are available in the search index. Additionally the following sub documents are available:
- Data-Set-Sub-Document of the data set containing this variable
- Study-Sub-Document of the study containing this variable
- List of Related-Publication-Sub-Documents of all publications using this variable
- List of Survey-Sub-Documents of all surveys using this variable
- List of Instrument-Sub-Documents of all instruments using this variable

## Survey Search Document
All fields of the domain object Survey are available in the search index. Additionally the following sub documents are available:
- Study-Sub-Document of the study containing this survey
- List of Data-Set-Sub-Documents of all Data Sets available in for this survey
- List of Variable-Sub-Documents of all Variables available for this survey
- List of Related-Publication-Sub-Documents of all publications using this survey
- List of Instrument-Sub-Documents of all instruments used by this survey
- List of Question-Sub-Documents of all questions used by this survey

## Instrument Search Document
All fields of the domain object Instrument are available in the search index. Additionally the following sub documents are available:
- Study-Sub-Document of the study containing this instrument
- List of Survey-Sub-Documents of all surveys using this instrument
- List of Question-Sub-Documents of all questions used by this instrument
- List of Variable-Sub-Documents of all variables used by the questions of this instrument
- List of Related-Publication-Sub-Documents of all publications using this instrument

## Question Search Document
All fields of the domain object Question are available in the search index. Additionally the following sub documents are available:
- Study-Sub-Document of the study containing this question
- Instrument-Sub-Document of the instrument containing this question
- List of Survey-Sub-Documents of all surveys using the instrument which contains this question
- List of Variable-Sub-Documents of all variables used by this questions
- List of Related-Publication-Sub-Documents of all publications using this question

## Related Publication Search Doument
All fields of the domain object Related Publication are available in the search index. Additionally the following sub documents are available:
- List of Study-Sub-Documents of all studies for which this publication was published
- List of Question-Sub-Documents of all question for which this publication was published
- List of Instrument-Sub-Documents of all instruments for which this publication was published
- List of Survey-Sub-Documents of all surveys for which this publication was published
- List of Data-Set-Sub-Documents of all data sets for which this publication was published
- List of Variable-Sub-Documents of all variables for which this publication was published
