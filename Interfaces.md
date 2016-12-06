# Interfaces
This page describes all interfaces of our platform.

Notice: all upload files have to be encoded in UTF8. At the moment you only can use Chrome to upload files (see Discussion [Issue 644](https://github.com/dzhw/metadatamanagement/issues/664)).

## Survey Import
For a given DataAcquisitionProject all Surveys can be imported.

The directory structure is as follows:
```
surveys
 |--surveys.xlsx
 |--images
      |--{{SurveyId}}_responserate_de.svg
      |--{{SurveyId}}_responserate_en.svg
```

The following example file shows the format of the **directory** which is accepted as upload: [Survey Import File](examples/import/surveys.zip)

## DataSet Import
For a given DataAcquisitionProject all DataSets and SubDataSets can be imported. The following example file shows the format of the **directory** which is accepted as upload: [DataSet Import File](examples/import/dataSets.zip)

The directory structure is as follows:
```
dataSets
 |--dataSets.xlsx
 |--subDataSets
         |--dataSetId.xlsx
```

## Variable Import
For a given DataAcquisitionProject all Variables can be imported. The following example file shows the format of the **directory** which is accepted as upload: [Variable Import File](examples/import/variables.zip)

The directory structure is as follows:
```
variables
 |--ds1
    |--variables.xlsx
    |--variables
       |--variableName.json
 |--ds2
    |--variables.xlsx
    |--variables
       |--variableName.json
```

## Question Import
For a given DataAcquisitionProject all Questions can be imported. The following example file shows the format of the **directory** which is accepted as upload: [Question Import File](examples/import/questions.zip)

For each Question there can be one image showing the question in its Questionnaire.

The directory structure is as follows:
```
questions
 |--questionId1.json
 |--questionId2.json
 |--images
      |--questionId1.png
      |--questionId2.png
```

## Related Publication Import
Globally (independent of any DataAcquisitionProject) it is possible to import Related Publication from CITAVI by exporting an excel (.xls) from CITAVI and importing it in our system. The following example file shows the format of the **excel file** (in the second line you will see the names of the fields from CITAVI) which is accepted as upload: [Related Publication Import File](examples/import/relatedPublications.xls)

## Citation
Globally (independent of any DataAcquisitionProject) import citation from CITAVI by exporting an BibTex-file and parsing it to a json. The following example file shows the format of the **json file** which is accepted as upload: [Citation Import File](examples/import/citation.json)

## Study Import
For a given DataAcquisitionProject one study can be imported. The following example file shows the format of the **directory** which is accepted as upload: [Study Import File](examples/import/study.zip)

The directory structure is as follows:
```
study
 |--study.xlsx
 |--releases.xlsx
```

## Instrument Import
For a given DataAcquisitionProject all Instruments with attachments can be imported. The following example file shows the format of the **directory** which is accepted as upload: [Instrument Import File](examples/import/instruments.zip)

The directory structure is as follows:
```
instruments
 |--instruments.xlsx
 |--attachments
      |--attachment1.pdf
      |--attachment2.pdf
```
The excel file `instruments.xlsx` must contain two sheets: instruments, attachments.
