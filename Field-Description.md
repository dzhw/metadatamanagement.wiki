# Glossary
This page contains definitions for the vocabulary used within our system.
<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Atomic Question](#atomic-question)
- [Bibliographical Reference](#bibliographical-reference)
- [Composite Question](#composite-question)
- [Data Acquisition Project](#data-acquisition-project)
- [Data Set](#data-set)
- [Questionnaire](#questionnaire)
- [Survey](#survey)
- [Variable](#variable)

<!-- /TOC -->
## Atomic Question
|field               |description             |
|--------------------|------------------------|
| **type**           |defines if the question is open or SingleChoice |
| **name**           | number of the question in the questionnaire |
| **sectionHeader**  | name of the topic/section in the questionnaire. Expressed in German and English. |
| **question text**  |  |
| **instruction**    |  |
| **introduction**   |  |

## Bibliographical Reference

## Composite Question

## Data Acquisition Project

## Data Set

## Questionnaire

## Survey

## Variable
* **dataType:** defines if the variable contains numeric or string data.
* **scaleLevel:** indicates the type of relationship (nominal, ordinal or continuous).
* **name:** A specific name for the variable which consists of prefix, root and suffix.
* **label:** A display label for the variable. Describes the content of the variable as short and accurately as possible. Expressed in German and English.
* **description:** A description of the content and purpose of the variable in addition to the variable label, e.g. information for coding (ISCO, ISCED...), scales (BIG 5) or interpretation. Is Optional. Expressed in German and English.
* **accessWays:** indicates the access way of the variable (CUF, Download-SUF, Remote-SUF, Onsite-SUF).
* **filterExpression:**  
* **filterDescription:** A description of the filter expression on the basis of the used variable and value labels (e.g. if sex==female). Expressed in German and English.
* **filterExpressionLanguage:** indicates the type of programming language of the rule (Stata, Spel)
* **distributionSvg:** chart with descriptive statistics of the variable (histogram or/and boxplot chart). In svg-format.
* **GenerationDetails:** Processing instructions of the variable (only filled if the variable is generated/derivated)
   * _description:_ A description of the generation/derivation instruction (rule) on the basis of the used variable and value labels (e.g. generate male=ja if sex==male). Expressed in German and English.
   * _rule:_ the generation instruction in a structured format (ruleExpressionLanguage) (e.g. generate var2=1 if var2==2)  
   * _ruleExpressionLanguage:_ indicates the type of programming language of the rule (Stata, R)
* **Statistics**:
* **Value**:
   * _code:_ A code/value of a category of the variable.
   * _label:_ A display label for a category of the variable. Expressed in German and English.
   * _absoluteFrequency:_
   * _relativeFrequency:_
   * _isaMissing:_

