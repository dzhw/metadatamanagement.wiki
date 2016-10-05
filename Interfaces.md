# Interfaces
This page describes all interfaces of our platform.

Notice: all upload files have to be encoded in UTF8.

## Survey Import
For a given DataAcquisitionProject all Surveys can be imported. The following example file shows the format of the **excel file** which is accepted as upload: [Survey Import File](examples/import/surveys.xlsx)

## DataSet Import
For a given DataAcquisitionProject all DataSets and SubDataSets can be imported. The following example file shows the format of the **zip container** which is accepted as upload: [DataSet Import File](examples/import/dataSets.zip)

The zip structure is as follows:
```
dataSets.zip
 |--dataSets.xlsx
 |--subDataSets
         |--subDataSet.xlsx
```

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

## Related Publication Import
Globally (independent of any DataAcquisitionProject) it is possible to import Related Publication from CITAVI by exporting an excel (.xls) from CITAVI and importing it in our system. The following example file shows the format of the **excel file** (in the seconde line you will see the names of the fields from CITAVI) which is accepted as upload: [Related Publication Import File](examples/import/relatedPublications.xls)

## Citation
Globally (independent of any DataAcquisitionProject) import citation from CITAVI by exporting an BibTex-file and parsing it to a json. The following example file shows the format of the **json file** which is accepted as upload: [Citation Import File](examples/import/citation.json)

## Study Import
For a given DataAcquisitionProject the only one study can be imported. The following example file shows the format of the **zip container** which is accepted as upload: [Study Import File](examples/import/study.zip)

The zip structure is as follows:
```
study.zip
 |--study.xlsx
 |--releases.xlsx
