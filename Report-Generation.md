# table requirements

## general requirements
- the tables should be in german 

## nominal and ordinal variables with <=20 values
- the table should consist of the attributes: Code (Values); Label; Frequencies; Percent; Valid Percent; sum (valid); sum (total). 
- valid and missing values should be seperated in the backend via the missing attribute ("missing":true/false)
- missing values should be situated below the valid values and seperated by \hline or \midrule ( see also [example table](https://github.com/dzhw/metadatamanagement-io/blob/master/development/excel/2016-04-06_Vorlage_Tabelle_Variablenreport.xlsx) )

## nominal (and ordinal) variables with >20 values
- use the table for nomial/ordinal variables as defined above
- if a variable has more than 20 values display only the first _and_ last 10 values and seperate them with one line consiting of three dots (...) (see also [example table, sheet nominal_ordinal_Liste](https://github.com/dzhw/metadatamanagement-io/blob/master/development/excel/2016-04-06_Vorlage_Tabelle_Variablenreport.xlsx) )

## metric variables
- there will be no tables for metric variables.  

# histogram requirements
