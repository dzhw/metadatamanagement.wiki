# Interfaces
This page describes all interfaces of our platform.

Notice: all upload files have to be encoded in UTF8.

## Survey Import
For a given DataAcquisitionProject all Surveys can be imported. The following example file shows the format of the **excel file** which is accepted as upload: [Survey Import File](examples/import/surveys.xlsx)

## DataSet Import
For a given DataAcquisitionProject all DataSets can be imported. The following example file shows the format of the **excel file** which is accepted as upload: [DataSet Import File](examples/import/dataSets.xlsx)

## Variable Import
For a given DataAcquisitionProject all Variables can be imported. The following example file shows the format of the **zip container** which is accepted as upload: [Variable Import File](examples/import/variables.zip)

The zip structure is as follows:
```
variables.zip
 |--variables.xlsx
 |--variables
         |--variableId.json
```

## Question Import
For a given DataAcquisitionProject all Questions can be imported. The following example file shows the format of the **zip container** which is accepted as upload: [Question Import File](examples/import/questions.zip)

For each Question there can be one image showing the question in its Questionnaire.

The zip structure is as follows:
```
questions.zip
 |--questionId1.json
 |--questionId2.json
 |--images
      |--questionId1.png
      |--questionId2.png
```

## Citation Import
Globally (independent of any DataAcquisitionProject) it is possible to import citations from CITAVI by exporting an excel from CITAVI and importing it in our system. The following example file shows the format of the **excel file** which is accepted as upload: [Citation Import File](examples/import/citations.xls)
