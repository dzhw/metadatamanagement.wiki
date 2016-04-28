### table requirements

**general requirements**

- [x] the tables should be in german 

**nominal and ordinal variables with <=20 values**
- [x] the table consists of the attributes: Code (Values); Label; Frequencies; Percent; Valid Percent; sum (valid); sum (total). 
- [x] valid and missing values should be seperated in the backend via the missing attribute ("missing":true/false)
- [x] missing values should be situated below the valid values and seperated by \hline ( see also [example table, sheet Tabellen Layout](https://github.com/dzhw/metadatamanagement-io/blob/aaa238105671ac21e08b73722938a16ed2cbf0e2/development/excel/2016-04-07_Inhalte_Variablenreport.xlsx) )


**nominal (and ordinal) variables with >20 values**
- [x] use the table for nomial/ordinal variables as defined above
- [x] if a variable has more than 20 values display only the first _and_ last 10 values and seperate them with one line consiting of three dots (...) (see also [example table, sheet Tabellen Layout](https://github.com/dzhw/metadatamanagement-io/blob/aaa238105671ac21e08b73722938a16ed2cbf0e2/development/excel/2016-04-07_Inhalte_Variablenreport.xlsx) )

**metric variables**

_we upated our decisions concering tables for metric variables_

- [x] there should be a table for metric variables with reduced informations in the valid section and full information in the missing section.
- [x] for the valid cases the table should onyl include the total number of cases
- [x] for the missing cases the table should include the differentiated missing codes with corresponding case numbers
- [x] the bottom line of the table should include the total number of cases (valid and missing) 
- [x] the table should include a cloumn with percentages (including all cases)

 _see also_ [_example table, sheet Tabellen Layout_](https://github.com/dzhw/metadatamanagement-io/blob/aaa238105671ac21e08b73722938a16ed2cbf0e2/development/excel/2016-04-07_Inhalte_Variablenreport.xlsx) 

# histogram requirements
