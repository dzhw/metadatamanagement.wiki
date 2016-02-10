# Interfaces
This page describes all interfaces of our platform.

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
 |--distributions
 |              |--de
 |                  |--variableId.svg
 |              |--en
 |                  |--variableId.svg
 |--values
         |--variableId.json
```

## AtomicQuestion Import
For a given DataAcquisitionProject all AtomicQuestions can be imported. The following example file shows the format of the **excel file** which is accepted as upload: [AtomicQuestion Import File](examples/import/atomicQuestions.xlsx)

## Concepts Import
Concepts are independent of a DataAcquisitionProject The following example file shows the format of the **excel file** which is accepted as upload: [Concept Import File](examples/import/concepts.xlsx)
