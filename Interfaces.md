# Interfaces
This page describes all interfaces of our platform.

Notice: all upload files have to be encoded in UTF8. At the moment you only can use Chrome and Firefox to upload files (see Discussion [Issue 644](https://github.com/dzhw/metadatamanagement/issues/664)).

<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->
- [Variable Import](#variable-import)
- [Question Import](#question-import)
- [Related Publication Import](#related-publication-import)
- [Dataset Report](#dataset-report)
	- [Tex Template Zip Structure](#tex-template-zip-structure)

<!-- /TOC -->

## Variable Import
For a given DataAcquisitionProject all Variables can be imported. The following example file shows the format of the **directory** which is accepted as upload: [Variable Import File](examples/import/variables.zip)

The directory structure is as follows:
```
variables
 |--ds1
   |--variableName.json
 |--ds2
   |--variableName.json
```

## Question Import
For a given DataAcquisitionProject all Questions for all Instruments can be imported at once. The following example file shows the format of the **directory** which is accepted as upload: [Question Import File](examples/import/questions.zip)

For each Question there can be many images showing the question in its Questionnaire.

The directory structure is as follows:

```
questions
|--ins1
   |--1.json
   |--images
      |--1
         |--1.png
         |--1.json
|--ins2
   |--5.json
   |--images
      |--5
         |--5_1.png
         |--5_1.json
         |--5_2.png
         |--5_2.json
         |--5_3.png
         |--5_3.json
```

The ins 2 Folder has the question 5, where the question has multiple images with different resolutions.


## Related Publication Import
Globally (independent of any DataAcquisitionProject) it is possible to import Related Publication from CITAVI by exporting an excel (.xls) from CITAVI and importing it in our system. The following example file shows the format of the **excel file** (in the second line you will see the names of the fields from CITAVI) which is accepted as upload: [Related Publication Import File](examples/import/relatedPublications.xls)

## Dataset Report

### Tex Template Zip Structure
A full functional example of the tex template can be found in the https://github.com/dzhw/metadatamanagement-io under datasetreport.

The templates are a combination of Latex and Freemarker. Freemarker scripts will be interpreted and replaced by the metadatamanagement backend server.

The zip structure is as follows:
```
TemplateExample.zip
 |--Introduction.tex
 |--Main.tex
 |--References.bib
 |--variables
         |--variable.tex
```

You find more information about the Dataset Report Generation here: https://github.com/dzhw/metadatamanagement/wiki/Tex-Template
