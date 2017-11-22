# Interfaces
This page describes all interfaces of our platform.

Notice: all upload files have to be encoded in UTF8. At the moment you only can use Chrome and Firefox to upload files (see Discussion [Issue 644](https://github.com/dzhw/metadatamanagement/issues/664)).

<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Survey Import](#survey-import)
- [DataSet Import](#dataset-import)
- [Variable Import](#variable-import)
- [Question Import](#question-import)
- [Related Publication Import](#related-publication-import)
- [Study Import](#study-import)
- [Instrument Import](#instrument-import)
- [Coding Scheme Import](#coding-scheme-import)
- [Dataset Report](#dataset-report)
	- [Tex Template Zip Structure](#tex-template-zip-structure)

<!-- /TOC -->

## Survey Import
For a given DataAcquisitionProject all Surveys can be imported.

The directory structure is as follows:
```
surveys
 |--surveys.xlsx
 |--images
      |--{{SurveyNumber}}_responserate_de.svg
      |--{{SurveyNumber}}_responserate_en.svg
 |--attachments
      |--attachment1.pdf
      |--attachment2.pdf
```

The following example file shows the format of the **directory** which is accepted as upload: [Survey Import File](examples/import/surveys.zip)

## DataSet Import
For a given DataAcquisitionProject all DataSets and SubDataSets can be imported as one excel file containing two sheets (dataSets and subDataSets). There is a third sheet for attachments, which references an attachment to a data set: [DataSet Import File](examples/import/dataSets.zip)
```
dataSets
 |--dataSets.xlsx
 |--attachments
      |--attachment1.pdf
      |--attachment2.pdf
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
For a given DataAcquisitionProject all Questions for all Instruments can be imported at once. The following example file shows the format of the **directory** which is accepted as upload: [Question Import File](examples/import/questions.zip)

For each Question there can be many images showing the question in its Questionnaire.

The directory structure is as follows:

```
questions
|--ins1
   |--1.json
   |--images
  	  |--paper
  				|--1
  						|--annotations
      						|--de
  										|--1.png
  								|--en
  										|--1.png
  						|--noannotations
									|--de
											|--1.png
									|--en
											|--1.png
|--ins2
   |--5.json
   |--images
			 |--digital
					 |--1
							 |--annotations
									 |--de
											 |--5.png
									 |--en
											 |--5.png
							 |--noannotations
									 |--de
											 |--5.png
									 |--en
											 |--5.png
					 |--2
				 			|--annotations
				 					|--de
				 							|--5.png
				 					|--en
				 							|--5.png
				 			|--noannotations
				 					|--de
				 							|--5.png
				 					|--en
				 							|--5.png
```

The general explanation of the folder structure is:
```
|--ins-{{instrument number}}
   |--{{question number}}.json
   |--images
  	  |--{{display type}}
  				|--{{increment number of different resolutions}}
  						|--{{annotations [or noannotations]}}
      						|--{{language within image}}
  										|--{{question number}}.png
```


## Related Publication Import
Globally (independent of any DataAcquisitionProject) it is possible to import Related Publication from CITAVI by exporting an excel (.xls) from CITAVI and importing it in our system. The following example file shows the format of the **excel file** (in the second line you will see the names of the fields from CITAVI) which is accepted as upload: [Related Publication Import File](examples/import/relatedPublications.xls)


## Study Import
For a given DataAcquisitionProject one study can be imported. The following example file shows the format of the **directory** which is accepted as upload. It contains one excel file containing three sheets (study, authors and attachments): [Study Import File](examples/import/study.zip)

The directory structure is as follows:
```
study
 |--study.xlsx
 |--attachments
      |--attachment1.pdf
      |--attachment2.pdf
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

## Coding Scheme Import
As publisher coding schemes which can be referenced by variables can be imported.

The directory structure is as follows:
```
codingSchemes
 |--codingSchemes.xlsx
 |--attachments
      |--attachment1.pdf
      |--attachment2.xml
```

The following example file shows the format of the **directory** which is accepted as upload: [Coding Scheme Import File](examples/import/codingSchemes.zip)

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
